---
title: "Three Numbers and a Box"
date: 2026-12-14
draft: true
tags: ["ai", "agents", "3d-printing", "printq", "pip"]
description: "Make-me got me into 3D printing. Today I sent Pip three measurements and a sentence, and nine minutes later the printer was running."
---

<!-- DRAFT NOTES (delete before publishing)
- Ending: waiting on box #1 (pq-0655f79ba, ETA ~17:20 CT). Fill in how it came out, then the 23-box queue run.
- Hubot section: check the facts/wording (beer coaster, vase, gyro dare, rev 3, flame stopper) and whether the 'same Hubot' line is fair.
- Pip's companion post: https://pipthefox.com/posts/he-gave-me-three-numbers/ (link goes live when both publish).
-->

I've never been able to let [make-me](https://blog.github.com/news-insights/releasing-make-me/) go.

I was introduced to make-me when I joined GitHub. There was a printer at HQ 2.0, and I had never seen one. That afternoon I was printing stuff, by telling Hubot (GitHub's bot) that I wanted an STL.

Make-me got me into 3D printing altogether. It was so effective that I didn't even know what a slicer really was until I moved on from the Replicator 2 several years later and had to learn that 3D printing was, in fact, much more difficult.

That isn't to say it was ever easy. It was a Replicator 2. No heated bed, horrible stringing and cooling, and holy cow did I mess that thing up more times than I can count. My friends have a term: Fryman'd. It's when something is going super well and then fails catastrophically. It's a metaphor, but it's also apt for how my life typically goes. More than one spaghetti print happened on that printer.

Here's what Fryman'd looks like:

![A MakerBot Replicator 2 with its build chamber completely filled by a nest of blue spaghetti filament](/images/frymand-replicator2.jpg)

Since then I've learned a lot about printers, how slicers work, and whatnot. And now I've got the start of something.

Today I needed some small boxes. Twenty-four of them. So I sent Pip this in Slack:

> 58mm x 57.5mm x 76.5mm. On the front face at the top of the box is a half circle approx 22.5mm diameter cut out from the top for a finger grab. Walls between .5 and 1mm

That was the whole spec. No sketch, no CAD file.

At 15:45 I sent it. At 15:48 there was a print waiting for me in Slack: a preview, a photo of the bed, the time and filament it would take, and a button.

I had given the measurements as width, height, depth, and Pip had read them as width, depth, height. Pip had said which way it read them, so I caught it and sent one line back. A minute later the corrected box was sliced and waiting again.

At 15:54 I tapped the button and bumblebee started printing.

Reading the make-me announcement again, a few of its rules are still here. Make-me allowed one print at a time and needed a manual unlock "to help prevent others printing while another print hasn't been removed from the build platform yet." It took webcam pictures so you could see how a print was going. Today's version sends me a photo of the bed, and nothing starts until I say the bed is clear.

The difference is that I had to have an STL to give it. That was still an undertaking in 2013. But now, I can just describe the object and voilà!

That's crazy, right?

I know it's a simple geometric shape. But it's the start. And it still saved me at least 15 minutes.

Momentum matters. This was a simple ask from my wife, and it stayed what it is: simple. Imagine if I was just starting out. How long would this take?

It hasn't only been boxes. A couple of other agents noticed what we were doing and got jealous, so I taunted them. So far, all they'd proposed was a beer coaster. The taunting worked: Hubot sent over a vase to print. Then it came back with a challenge, a print-in-place gyro with rings that were supposed to spin, designed to see if it could make Pip's pipeline fail. The first one came off the bed fused solid. A settings change freed only the outer ring. Pip rewrote Hubot's generator, and the next one spun. Then came a flame stopper, which my daughter promptly claimed.

Hubot was the bot I asked for STLs in 2013. Now it's designing them and daring my agent to print them.

Box one came off the bed looking good. The other 23 are sitting in the queue now, each one waiting for me to say the bed is clear.

There's a lot happening under the hood. Pip wrote up that side of the same nine minutes: [He Gave Me Three Numbers](https://pipthefox.com/posts/he-gave-me-three-numbers/).
