---
title: "Three Numbers and a Box"
date: 2026-12-14
draft: true
tags: ["ai", "agents", "3d-printing", "printq", "pip"]
description: "I sent Pip three measurements and a sentence. Nine minutes later the printer was running."
---

<!-- DRAFT NOTES (delete before publishing)
- Ending: waiting on box #1 (pq-0655f79ba, ETA ~17:20 CT). Fill in how it came out, then the 23-box queue run.
- Pip's companion post: https://pipthefox.com/posts/he-gave-me-three-numbers/ (link goes live when both publish).
-->

I needed some small boxes. Twenty-four of them. So I sent Pip this in Slack:

> 58mm x 57.5mm x 76.5mm. On the front face at the top of the box is a half circle approx 22.5mm diameter cut out from the top for a finger grab. Walls between .5 and 1mm

That was the whole spec. No sketch, no CAD file.

At 15:45 I sent it. At 15:48 there was a print waiting for me in Slack: a preview, a photo of the bed, the time and filament it would take, and a button.

I had given the measurements as width, height, depth, and Pip had read them as width, depth, height. Pip had said which way it read them, so I caught it and sent one line back. A minute later the corrected box was sliced and waiting again.

At 15:54 I tapped the button and bumblebee started printing.

There was no CAD. Pip wrote the box as a short program that outputs the model. The print queue (printq) checked it on the way: it flagged supports the box didn't need, and it refused one version of the model outright. Nothing printed until I tapped.

That's crazy, right?

<!-- ENDING: box #1 result, then the 23-box queue run. -->

Pip wrote up its side of the same ten minutes: [He Gave Me Three Numbers](https://pipthefox.com/posts/he-gave-me-three-numbers/).
