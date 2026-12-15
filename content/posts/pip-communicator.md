---
title: "Pip's Communicator"
date: 2026-12-08
draft: true
tags: ["ai", "agents", "homelab", "pip", "esp32", "voice", "home-assistant"]
description: "A push-to-talk badge for my agent: an M5StickS3, a gateway on my cluster, a three-tier router and a message queue. Two and a half days, with the gory details."
---

<!-- DRAFT NOTES (delete before publishing)
- Sources for every quote and number: ~/clawd/plans/active/blog-communicator-demo/blog-notes.md
- [James: ...] marks a spot for your own story or opinion. Everything else is from the record.
- Video file goes in static/video/pip-communicator-demo.mp4 (not committed yet).
- Boot animation was still being built when this was drafted; add it if it lands before publishing.
- Model bake-off was still running; the paragraph under "The router" says so. Update or cut.
-->

<video controls playsinline style="max-width: 100%; margin: 1.5em 0;">
  <source src="/video/pip-communicator-demo.mp4" type="video/mp4">
</video>

[James: one or two lines on what's in the video. For example: lights, the TV input, the Vestaboard and a video on nexus-core, all by voice from the badge.]

Pip is my agent. It's a fox. Until Sunday I talked to it in Slack and on a phone extension. Now it also lives on a badge about the size of a pack of gum: an M5Stack StickS3 with a screen, a speaker, a microphone, an accelerometer and two buttons. Hold the big button, talk, let go, and Pip answers out loud.

This post is long. I asked for the gory technical details, so they're all here: what got built, what broke, and how it was discussed, using my own messages as the timeline.

## The demo

Four things, by voice, from the badge:

1. "Turn off the office lamps." / "Turn on the office lamps."
2. "Office TV to the dashboards." and back: "Office TV to Apple TV."
3. "Send a message to the Vestaboard saying hello from Pip."
4. "Open a video on nexus core." Then "Close it."

None of these goes to the big model. The intent router (more on it below) matches each one as an exact phrase in
about a millisecond, and the gateway acts:

| Say | What runs | Time to the effect (measured 2026-12-08 with typed text into the same pipeline; speech-to-text comes on top) |
|---|---|---|
| office lamps off / on | a Home Assistant service call from the gateway, both lamps at once | 0.3 to 0.5 s from the text reaching the gateway to both lamps changing, 3 of 3 off/on cycles |
| office TV to the dashboards | a Home Assistant script: an MQTT message to the kiosk Pi, which takes the TV's input over HDMI-CEC | within a second in the script's own tests |
| office TV to Apple TV | the other script: the Apple TV sleeps, waits, wakes, and claims the input | about 20 s, because the Apple TV ignores a wake right after it went to sleep |
| a Vestaboard message | Pip's machine sends a timed message to the office Vestaboard Note: it saves what the board showed, shows ours for 60 s, then puts the old one back | 0.13 s to the board write (then the flaps take a few seconds) |
| a video on nexus core | Pip's machine starts a fullscreen player in my desktop session, playing one fixed clip | 0.4 s to the player starting; "close it" stops it in 0.2 s |

[James: what it's like to say these out loud. You said earlier: "I'm still blown away how fast the response is to turn on and off the lights is" (2026-12-08, 12:24 CT).]

Lights were already fast. The TV, the Vestaboard and the video were not: before today the router heard them as
"say that again" or sent them to full Pip, which takes seconds and is the wrong tool for flipping an input. So for
the demo Pip added a small table of named commands to the router. Each one is an exact phrase. A sentence that
names one of those things without matching a phrase gets a question back, never a guess:

- "Send a message to the board." -> "To put a message on the Vestaboard, say: send to the Vestaboard, then the message."
- "Send a message to the Vestaboard." -> "What should it say?" and the next thing I say is the message.
- "Play the video." -> "Play the demo video on nexus core?" and only "yes" plays it.
- "Change the TV input." -> "Say: office TV to the dashboards, or office TV to Apple TV."

The Vestaboard and the video run on Pip's machine, not in the cluster, through the same relay that carries
tier 2. The relay only knows three fixed actions (a Note message, play the clip, stop the clip). The badge can ask
for one of them by name, with a message of up to 45 characters for the board. It can't send a command. Phone
extensions, which only get tiers 0 and 1, can't ask for them at all.

Getting there took three tries. The first two broke in different ways:

- The router's container image listed its Python files by name. The new commands file wasn't on the list, so the
  new version crashed on start, and Kubernetes kept the old one running. The first test went to the old router,
  which sent "send a message to the Vestaboard" to full Pip. Pip answered from its own session: it hadn't sent
  anything, and it asked before doing something it wasn't sure about ("Should I close Firefox on nexus-core?").
  The Dockerfile now copies every Python file.
- The relay runs as a sandboxed user service. Inside that sandbox, ssh refused the system's own config files
  ("Bad owner or permissions"), so "open a video" failed with "That didn't work. Try again?" The relay now runs
  ssh without the system config.
- The third try worked.

The clip is the Big Buck Bunny trailer (Blender Foundation, CC BY 3.0).

[James: keep the clip credit if the clip is in the video. How the recording went, and which take you kept.]

## How it started

Sunday, 2026-12-06, 12:07 CT, I sent Pip this:

> Ok, so the fun thing… remember the communicator idea shared with me at the offsite? I want to see if we can do something with it today.

The ask was small on purpose: push a button, send my voice to a service on ox (my cluster), turn it into text, turn that back into speech in Pip's voice, and play it on the device. "sort of a pip echo service." I also wanted a way for Pip to get my attention, like Navi's "listen" in Ocarina of Time, and I noted "I assume we could use NATS once we figure out the workflow to tie it into you, but I want to get this loop working".

[James: the offsite and where the communicator idea came from.]

At 13:21 CT:

> That’s pretty good! It works!

Eleven minutes later I set the direction for everything that followed:

> Cool! Get that as lean as you can, and then we’ll hook you up to some stuff. My thought was a preprocess with a jev like model, add context, and then route to appropriate model. Like, not every request needs full pip.

### v0: the echo loop

The first version was a Python/FastAPI service, `comm-gateway`, running on ox. The badge holds a WebSocket (TLS, through the cluster's main gateway with a Let's Encrypt cert) and streams 16 kHz PCM while the button is held. On release the gateway transcribes it in-process with faster-whisper and speaks the result back with ElevenLabs, using the same voice ("Callum") Pip uses on the phone.

Speech-to-text runs on CPU with the `base.en` model. `small.en` was about three times slower (4.2 s vs 1.3 s for 2 seconds of audio) with no gain on short commands, so it stayed on `base.en`.

Three things went wrong on the way to "It works!":

- **The screen and speaker didn't work at all.** M5Unified 0.2.10 bundles an M5GFX that can't drive the StickS3's screen or audio. Firmware 0.1.0 ran headless and crashed on playback. Moving to M5Unified/M5GFX 0.3.1 fixed it.
- **TLS ran out of memory.** The StickS3's PSRAM is octal. With the PlatformIO memory type set to `qspi`, PSRAM isn't found, and the TLS handshake runs out of memory. `qio_opi` is the right setting.
- **The device token showed up in an access log.** The first firmware put its token in the WebSocket URL, and the URL got logged. Pip rotated the token. The device now sends it in an `Authorization` header and access logging is off for that path.

## v0.3: a fox, a brain, and full Pip

Monday evening, 2026-12-07, I used it for a while and sent Pip a list. The first item:

> First off, there is a distinct lack of fox on the screen. :slightly_smiling_face:

I wanted the fox to animate while I talk, while Pip listens, while it talks, and when it wants my attention: "Some screen flashing for sure, and then maybe a jumping fox?" I also wrote "When the screen isn’t in use for a bit, it could probably go off for more power savings" and "I tried to do some sort of “turn on the light” earlier, and it didn’t."

Pip handed the work to helpers (sub-agents with a written brief and a handoff file at the end).

### The fox

The fox is drawn from primitives, not sprites: about 5 KB of code, no art to license, and the ears can rotate and the mouth can move freely. Every frame is drawn into a 240x135 sprite in PSRAM and pushed once, so there's no flicker. The states are idle (blinks, ear twitches, and a random flourish every 12-32 s: tail wag, look around, hop, yawn, sparkles, head tilt), listening, thinking, talking (the mouth follows the loudness of the reply at the current playback position), attention, shrug, nap, off and offline.

"Hey, listen!" flashes the screen and plays one of four jump animations for 1.4 s before the chime and the voice. Attention first, words second.

The screen dims after 30 s and turns off after 2 minutes. The badge has a BMI270 accelerometer, so picking it up wakes it (polled at 10 Hz only while dimmed or off, two of three samples over a threshold, 8 s cooldown) with a startled hop. A later firmware also rotates the display to match how you hold it: portrait puts the fox on top with text underneath, landscape puts them side by side.

At 04:46 CT on Tuesday, after a round of UI changes:

> Keep the fox ears as is.

They're in the decision log now. Future UI work changes other parts.

[James: anything about watching the fox for the first time.]

### Three tiers

Not every request needs full Pip, so the gateway routes each transcript:

- **Tier 0: Home Assistant Assist.** "Turn on the office lamp", "what's the temperature in the living room". The gateway has its own non-admin Home Assistant user. A temperature question was decided in 12 ms.
- **Tier 1: a local LLM.** qwen3.5-122b on vLLM in the cluster, with a cached summary of the house. It handles phrasings Assist doesn't, like "it's way too dark at my desk in the serious office" (decided in 846 ms).
- **Tier 2: full Pip.** Anything the first two can't place goes to a real OpenClaw session.

Measured from button release to sound (typed test input, so no speech-to-text), tier 0 was 295-425 ms warm and tier 1 was 1037-1084 ms.

Safety lives in the gateway, not in Home Assistant or a prompt. Home Assistant has no per-user service permissions, and Assist acts before the caller sees what it matched. So transcripts that mention security devices skip Assist entirely, and every tier-1 call goes through a domain/service allowlist and an entity deny list. "Unlock the front door" gets refused, and the fox shrugs. A refusal never escalates to tier 2: a "no" from a gate isn't retried by a stronger model.

The first live test also showed why routing would need more work later: "turn on serious office lamp 1" made Assist switch on both office lamps.

### Tier 2: a relay to a real session

The obvious way to reach full Pip is OpenClaw's `/v1/responses` endpoint. The problem is the gateway token: it has full operator scopes. I picked option A, a small relay on foxden-1 (the machine Pip runs on), so that token never leaves that host. The relay accepts `POST /ask` only from the cluster's node addresses, with its own bearer token, and forwards to one fixed session, `agent:main:communicator`. The pod only holds the relay token. Turning on the endpoint hot-applied with no gateway restart.

Every tier-2 exchange is mirrored into my Slack DM, so there's a written record of what the badge said.

The first tier-2 turn took 40 s to first text (a cold session with tool use). Follow-ups took about 2.3 s. So the badge says "Hmm, let me think." right away (1.2 s after release in the test) and switches the fox to its deep-thinking face while it waits.

## Tuesday: everything that broke

Tuesday, 2026-12-08, was a long day of carrying it around. Most of what follows came from that.

### The 60-second cap

The relay originally capped a run at 60 s, and OpenClaw cancels a run when its client disconnects. Long tier-2 requests just died. Now the relay owns the upstream run. If there's no text within 12 s (not 10: real answers had arrived at 9.8 s and 14.3 s), the badge hears "On it", the run continues as a background job for up to 15 minutes, and the relay pings the badge with a short summary when it's done. The full answer goes to my DM. The live proof was a 96-second run that finished after the badge had hung up.

One run per device, and no queue. If a run is going, a new question gets "I'm still working on the last one. I'll ping you when it's done." A question answered 15 minutes later would be out of context.

At 05:11 CT I also set rules for the channel itself, the most important one being:

> the channel can be “single threaded”, but it can’t be blocked by doing something.

Real work goes to helpers. If too many are running, the request becomes a backlog issue with a follow-up.

### A phone line onto the same loop

Pip already had a phone extension, 700, on my Asterisk box. It's now a thin adapter onto the badge's loop: pip-voice answers the call, bridges the audio out, splits turns by voice activity, and streams each turn to comm-gateway as a device of its own. The gateway has a per-device policy: the badge and my desk phone get all three tiers, any other phone gets tiers 0 and 1 and hears "On this line I can only help with the house."

The first calls were silent. Asterisk 22.8 never forwards externalMedia audio in `slin16` to a ulaw SIP caller. A `slin16` tone bridged into a live call reached the caller as 0 packets; the same tone in ulaw arrived 280 of 280. pip-voice now speaks ulaw and converts it itself.

On one of the test calls, "Turn off the office lamp" made tier 1 switch off lamp 2 instead of lamp 1. Remember that one.

Barge-in works on both: press the button (or start talking, on the phone) while Pip is talking, and it stops, cancels the text-to-speech stream and any relay run, and takes the new question. A tier-2 follow-up gets "(I cut off your last answer.)" so the session knows.

### Battery

At 09:01 CT, in a thread about adding a shelf speaker:

> It’s more about battery life. The small communicator lasts what… an hour?

Pip answered "Closer to 3 hours than 1", from the badge's own percentage readings. I was closer. The measured idle drain on firmware 0.3.4 was 552 mV/h, about 64 %/h: roughly 1.4 to 1.6 hours from full to empty.

Pip had been wrong because the percentage was wrong. The StickS3 uses M5Stack's M5PM1 power chip. M5Unified reports voltage, USB and charge state, but battery current reads 0, and the percentage is a straight line on voltage: `(mV - 3300) / 8`. A full 80-minute discharge (4146 to 3288 mV) and a 3 h 40 min charge gave a real curve. The new gauge uses that table, smooths it, subtracts a charging offset on USB, and doesn't move backwards. Replayed on the same day's data, the old gauge said 100 % 51 minutes before the battery was actually full.

The badge pushes its status over the WebSocket it already holds (on connect, every 5 minutes, on plug and unplug, and at 20/10/5 %), and the gateway exports it to Prometheus. Nothing polls the device. At 10 % it says "I'm getting sleepy. Plug me in, please."

Power saving since then: the mic and speaker are off between turns (0.3.4 kept the mic running all the time), and Wi-Fi uses modem sleep while idle and full power from the button press until a second after playback ends. The side button (KEY2) toggles the screen off and keeps it off until a notify or a button press. ("Confirmed KEY2 works.", 12:18 CT.) A drain test after these changes hasn't been run yet.

[James: battery result from the after-fix drain test, if you run it before publishing.]

### The reboots

Two notifications in a row rebooted the badge. All three resets that morning happened within a minute of plugging in a nearly empty battery (3.29 to 3.35 V), and one happened 4 s after boot with no audio playing at all. The likely cause is a brownout: the speaker ran at volume 255 times a gain of 3, with a full-scale chime, on a cell that couldn't supply it. It isn't proven. The firmware now caps the speaker below 3600 mV and reports the ESP32's reset reason on every connect, so the next one will say what it was.

### The stutter

Firmware 0.3.5 dropped the CPU to 80 MHz while napping and switched it back to 240 MHz when audio started. I heard stutter. Pip added a counter for gaps in playback (the speaker queue running dry). Across 9 long notifies on 0.3.5, 4 started from a nap with a clock switch mid-audio, and 1 had a 998 ms gap, on a switch. On 0.3.6 with no clock changes: 3 of 3 from a nap, 0 gaps. That's thin evidence, so Pip removed every clock change instead of trying to prove one safe.

### The lost reply, and the queue

At 09:45 CT:

> There is def some connection issues with the communicator now. So, it went into reconnecting mode, and then when reconnected didn’t get your reply. I’m wondering if we need to do a queue system and ack so that things get delivered. We have NATS

Around the same time (09:44 CT), a helper redeployed the gateway while a tier-2 answer was streaming and cut it off.

Now every reply, tier-2 answer and notification is written to a NATS JetStream stream before it's spoken: the final text, not audio and not the question. The badge acks each message after it finishes playing and sends `resume` on every connect. The gateway replays anything unacked and less than 10 minutes old, starting with "You missed this." Older ones go to my DM. A replay only re-runs text-to-speech, never the router or Pip, so a replay can never switch a light twice. Acks live in the same stream and are read by direct get, so there's no consumer state to lose when the gateway restarts. Barge-in counts as an ack, so an interrupted answer never comes back.

The proofs: kill the gateway pod 2 s into a tier-2 answer (the badge reconnected 5 s later and replayed 554 characters), reset the badge mid-reply (623 of 623 characters replayed), interrupt then drop the connection (nothing replayed), and send a notification while the badge is offline (queued, played 86 s later).

The live runs found more bugs than the tests did:

- Tier-2 clauses were stored when spoken, not when they arrived. A pod kill replayed only 115 of 652 characters.
- A notification could cut off the tail of a reply that was still playing. The audio lock is now held until the badge acks. (The gateway also paces speech at 1.5x real time now instead of sending it as fast as it can. That took the barge-in ack from 2.5 s to 38 ms, since the badge no longer has about 500 KB of speech queued.)
- The DM mirror timed out at 10 s while the send took 13 s, which risked duplicate messages.
- Long notifications returned 504. Waiting for playback ran past the ingress proxy's ~15 s timeout, even though the badge played them fine. `/v1/notify` now returns 202 with an id in about 17 ms, and a retry with the same id plays nothing.

One gap was left: if the gateway died while the relay was still streaming, the clauses it never received were lost (66 of 620 characters in one proof). The relay now posts the whole answer back to the outbox in that case, and the badge replays all of it once.

### Scrolling text

Long answers scrolled off the screen. The gateway now asks ElevenLabs for its stream with timestamps (the same audio, with character times that arrive ahead of it) and sends the badge a list of word offsets and audio times. The firmware keeps the spoken line one row above the bottom and eases the scroll in pixel steps. In the live tests (26, 42 and 14 lines), drift was 0. The reply buffer went from 30 s to 90 s so a 48 s answer plays whole.

## The router

At 12:24 CT:

> I’m still blown away how fast the response is to turn on and off the lights is. That will really help with debugging when we try and get voice working consistently through the house.

Then, at 12:25 and 12:27:

> Yeah, that’s why I was suggesting a Jev tier or something to be able better sort the vague or misspoken requests into intent properly, and then route as needed

> I do feel like you could work on that intent router now. Device firmware and routing should be different layers.

The day's misses were in the logs: "turn on or turn off the office lamp", office lamp requests that landed on lamp 1 or lamp 2 by guess (the lamp 2 call above), "Turn the lights into paper", and a kitchen-light answer that read out raw entity names.

The router is its own service, `comm-intent`. The design:

1. **Rules first.** A cached catalog of exactly what Assist exposes (354 entities in 29 areas) is matched deterministically, in about 1 ms.
2. **The model only classifies.** When the rules can't decide, qwen3.5-122b (with a JSON schema) classifies the request and may repair the sentence. Its output goes back through the same rules, so a model guess can never become a target.
3. **Read-back.** If the model changed the sentence, the badge asks "Did you mean: ...?" before acting.
4. **Ask instead of guess.** "Turn off the office lamp" now gets "Lamp 1 or lamp 2, or both?", and the answer ("lamp one") completes the pending turn. Locks, garage, alarm and power need an explicit verb, never "all of them", and the gateway's own deny list still applies on top.

The eval has 48 cases (55 turns), runs in CI, and also runs against the live model before deploy: 55 of 55, 0 wrong actions. The live run caught two things a stub never would have. The model "repaired" "lamps of" into "lamps on" (the opposite of what was meant), which is why model-changed sentences are always read back. And with the queen room's overhead light offline, the rules picked the only online light in that room, the closet. Ambiguity is now judged over every match, online or not, and an offline target is reported ("Overhead light is not responding."), never swapped.

The rules path takes about 1 ms and the model path had a median of 292 ms. Badge time to first sound on tier 0 went from 247-342 ms before the router to 219-292 ms after. A flag (`INTENT_ROUTER=on|shadow|off`) turns it off without touching firmware.

At 13:25 I asked whether new models could be run against those same tests. At 13:26:

> We don’t have any workflows using these models yet…. go nuts.

A bake-off of small models against the 122B was running when this was written. The 122B's baseline on the eval: 55 of 55, 0 wrong, p50 281 ms, p95 354 ms.

[James: bake-off result, or cut this paragraph.]

## The architecture, as of Tuesday afternoon

![Pip Communicator architecture: the badge and the desk phone talk to comm-gateway, which uses comm-intent and three tiers (Home Assistant, a local LLM, and full Pip through a relay), with a NATS JetStream outbox](/images/pip-communicator-architecture.svg)

In two and a half days the firmware went from 0.1.0 to 0.3.12. Every change went through a merge request with CI, every helper left a handoff, and every fact above came from those handoffs, the project's docs, or my DM with Pip.

[James: what the helpers-and-handoffs workflow was like from your side, if you want it here.]

## What's next

Still open: a battery drain test on the new power settings, a boot animation (being built as I write this), and voice through the rest of the house, which is the part the light-switch speed matters for.

At 13:42 CT on Tuesday:

> Super fun project

[James: your ending.]
