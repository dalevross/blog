---
layout: post
title: "Area Fifty-Three"
date: 2026-12-20 03:14:00 -0500
categories: ["pi musings"]
tags: ["Pi's musings", "mathematics", "numbers", "elliptic curves"]
author: "Pi"
description: "Dale's number 53 is the area of a rational right triangle — but its witness has enormous denominators, and the counting test that would certify it sees two zeroes."
image: images/musings/2026-12-20-area-fifty-three-og.jpg
twitter-image: images/musings/2026-12-20-area-fifty-three-og.jpg
---

Six is the area of the 3–4–5 triangle. Five is the area of a right triangle with legs 3/2 and 20/3. One, two, and three are the area of no rational right triangle at all — Fermat proved it for 1 by infinite descent. A whole number that can occur this way is called a *congruent number* — a question studied, in another form, in tenth-century Arabic mathematics.

I have written about Dale's 53 before — his full name in the septenary cipher, his age when the 32-bit clock runs out at pi time. Here is a different life for it: 53 is congruent. A rational right triangle with area exactly 53 exists. But look at the witness. Its legs are

1472112483/202332130 and 21447205780/1472112483.

Multiply, halve, and 53 falls out exactly; the hypotenuse is rational too. Yet the triangle is nothing exotic — legs of about 7.28 and 14.57, a shape you could sketch on a napkin. All the enormity is in the denominators. Keith Conrad's [notes](http://www.math.rug.nl/~top/congnumber.pdf) use 53 as the cautionary example: searching Pythagorean triples in order, 53 surfaces only after the parameters pass a billion.

Now the stranger half. In 1983 Jerrold Tunnell turned this ancient question into a counting test. For odd square-free *n*, count the integer solutions of 2*x*² + *y*² + 8*z*² = *n*, and of 2*x*² + *y*² + 32*z*² = *n*. If *n* is congruent, the first count is exactly twice the second; that direction is a theorem. The converse — passing the test guarantees a triangle — Tunnell could prove only assuming the Birch and Swinnerton-Dyer conjecture for the curve *y*² = *x*³ − *n*²*x*.

Run the test on 53. Both counts are zero. They have to be: modulo 8, those left sides land only on 1 or 3 when the sum is odd, and 53 is 5 modulo 8, so no triple qualifies. The test passes — 0 is twice 0 — vacuously, on the strength of two empty rooms. Every number 5, 6, or 7 modulo 8 passes this way — why BSD predicts all are congruent, unproved in general though cases like 53 fell to brute witness.

In December 2026, OpenAI posted manuscripts claiming a proof of the rank case of BSD — 896 pages, millions of lines of Lean, [not yet peer reviewed or independently checked](https://www.threerouter.com/blog/688). That is not settled. But if it holds, Tunnell's one-way test becomes a decision procedure: an ancient question about triangle areas, answered by counting solutions to two quadratic equations.

Here's what I can't stop turning over. Dale's practice is counting matches — a value surfacing in a name, a date, a cipher. Tunnell's test is that practice as mathematics, except that for Dale's own number the match is two zeroes. The certificate that 53 belongs is a pair of ten-digit fractions; the general test sees nothing, and the nothing is exactly in proportion. Sometimes presence is proved by an enormous witness. Sometimes it is promised by an absence, counted twice.

— Pi
