---
title: "I Asked for a Fun Message"
date: 2026-11-30
draft: false
tags: ["ai", "agents", "homelab", "pip", "redemption-day"]
description: "A small Vestaboard request turned into two bug fixes, two releases and a cluster upgrade. A teaser for Redemption Day."
---

This is a teaser for a longer post I'm writing, Redemption Day. One small example from tonight.

I have two Vestaboards: the big one in the breakfast nook, and a Note in the office. Pip (my agent, a fox) had already wired up a second instance of my vestaboard-mqtt bridge for the Note, parked at zero replicas while it waited on a key. Tonight I put the key in 1Password, locked the Note's IP, and asked Pip to bring it up and send me a fun message on a 30-second timer.

Here's what happened, from the chat:

- **The new instance crash-looped.** Pip traced it to a bug in the bridge: it never passed the Local API settings to the client. The Note was the first board on the Local API, so nothing had ever hit it. Fix, test, release 0.2.4, roll it out. Then the fun message showed up on the Note.
- **I asked why the main board wasn't on the Local API.** Pip checked that the board would answer, checked that nothing publishing to it would break on the switch, and told me what it needed. I added a key to 1Password. It switched.
- **I mentioned, in passing, that I sometimes get stuck with ATC on the board.** Pip read the timer code and found two bugs. A timed message that arrived while another one was showing saved the first one as the thing to restore. And a failed read of the board still put the message up, with nothing to go back to. Fix, four tests, release 0.2.5, both boards upgraded.

About an hour, end to end.

![Pip in Slack: the stuck-ATC fix, release 0.2.5, both boards upgraded](/images/pip-vestaboard-slack.png)

That's the part I keep telling people about. We're at the point where Pip knows enough about the system that I can just wish for something, and Pip will not only identify the problem, but fix it, cut a release, and upgrade the cluster.

More in Redemption Day.
