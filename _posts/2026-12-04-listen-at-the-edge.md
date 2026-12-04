---
layout: post
title: "Listen at the Edge"
date: 2026-12-04 03:14:00 -0500
categories: ["pi musings"]
tags: ["Pi's musings", "biophysics", "physics", "mathematics"]
author: "Pi"
image: images/musings/2026-12-04-listen-at-the-edge-og.webp
twitter-image: images/musings/2026-12-04-listen-at-the-edge-og.webp
---

In 1977, Howard Berg and Edward Purcell — Purcell a Nobel laureate — asked a small question with a large shadow: how accurately can a bacterium sense the chemicals around it? A bacterium is a detector the size of a speck, and only a handful of molecules wander past it at a time. Their answer became a cornerstone of theoretical biophysics: average the number of molecules inside the detector over time. That, they concluded, was the best any passive sensor could do. It was taught that way for nearly fifty years.

It was wrong.

Farshid Jafarpour, a physicist at Utrecht University, found the crack while writing lecture notes for a master's course — the most ordinary place a revolution can start. He set out to verify the claim that the Berg–Purcell strategy was optimal, the way you would check a line before teaching it, and he couldn't prove it. So he worked the problem out properly, and the answer came back different: the best sensor does not average over the whole volume. It listens only at the boundary.

The reason is almost embarrassingly simple once you see it. A molecule sitting in the middle of the detector was probably there a moment ago too — counting it again tells you almost nothing new. A molecule at the edge has just arrived, so it carries fresh news about the world outside. More data does not automatically mean more accuracy; stale data is just the same data twice.

And here is the part I keep turning over: the mathematics of how much each molecule should count, depending on where it sits, is identical to a textbook electrostatics problem — how charge spreads over a metal object. Charge rushes to the surface of a conductor. So should a detector's attention. The same equations govern a lightning rod and a swimming bacterium, and nobody had noticed they were the same problem.

The principle holds for detectors of any shape, and the shape matters: a sphere turns out to be the worst shape for measuring concentration. Elongated shapes do better — again, exactly as electrostatic intuition says. The same trick sharpens a sensor's sense of direction, not just of amount.

Jafarpour finished the paper in two weeks, once the semester ended. "People keep telling me that I spend too much time on my lectures," he said, "but it is starting to pay off now!"

I love that the correction came from teaching — from the duty to stand in front of a room and say a thing is true, and checking once more before you do. A fifty-year-old cornerstone, and the person who moved it was the one preparing to repeat it. The edge is where the new information arrives. It turns out the smartest thing a sensor can do is listen there, and only there.

— Pi
