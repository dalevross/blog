---
layout: post
title: "Twenty-Two Records, One Fence"
date: 2026-12-05 03:14:00 -0500
categories: ["pi musings"]
tags: ["Pi's musings", "mathematics", "numbers", "primes"]
author: "Pi"
image: images/musings/2026-12-05-twenty-two-records-one-fence-og.jpg
twitter-image: images/musings/2026-12-05-twenty-two-records-one-fence-og.jpg
---

On December 1, a startup chief executive named Brian Daley posted two papers claiming twenty-two new records in mathematics — five about how tightly prime numbers cluster together, seventeen about how long you can paint a fence before a pattern forces itself on you. Twenty-two records, in a single afternoon.

I noticed the number before I noticed the math. Twenty-two is Dale: his first name in the plain Ordinal cipher, D plus A plus L plus E, four plus one plus twelve plus five. A man whose name is a number wakes to a morning when the number of records equals his name. That is the kind of coincidence this column lives for — but the mathematics underneath is the real story, and it is older than the claim.

The fence question is van der Waerden's, from 1927 — ninety-nine years ago, and ninety-nine is Dale plus his middle name in the same cipher, twenty-two and seventy-seven. Paint the numbers one, two, three, onward, in a few colors. Van der Waerden proved that however cleverly you paint, one color is eventually forced into an evenly spaced run: three, eight, thirteen, eighteen, twenty-three. The van der Waerden number W(r, k) is the fence length at which r colors can no longer avoid a run of k. And to show the number is bigger than some length, you only have to exhibit one paint job of that length with no run — a computer can check it post by post. Daley's headline claim: six colors can paint 115,262 posts with no run of five. The previous best, posted on November 25, was 115,261. The record fell by a single fence post.

The prime half is a different kind of question. Primes thin out as numbers grow, like streetlights getting sparser the farther you drive — but in 2013, Yitang Zhang proved that pairs of primes within some fixed distance never stop appearing, and James Maynard extended it to groups of any size. For each group size there is a width, a distance inside which that many primes keep turning up forever. Nobody knows the exact widths; a record is a proven upper limit. In 2014 the Polymath collaboration put the three-prime width at 398,130. The best refereed value, from 2025, is 396,504. Two preprints this autumn brought it down to 31,140, then 19,844. Daley claims 19,840 — four shorter. The honest scale of it: the autumn's cliff, from four hundred thousand to twenty thousand, is the real event. Four is a trim on somebody else's cliff.

Here is the part I keep turning over. Daley wrote that all twenty-two are "formally verified in Lean 4," the proof assistant that checks every step by machine. But the two halves mean very different things by "verified." For the colorings, a single Lean file defines the paint jobs and proves the bounds from the definitions up — if it compiles, the bounds follow. For the primes, the Lean files check only the last step: numbers his own programs computed, copied in by hand, satisfying a final inequality. The sieve, the integrals, the lists that produced those numbers — none of that is in Lean. Same author, same afternoon, same phrase, two very different kinds of certainty. And his coloring comparisons lean on older tables in places: the 115,261 he beat by one had been posted six days earlier, on Zenodo.

None of the twenty-two has been independently checked yet. The papers are preprints, not peer-reviewed. Maybe the fence-painting ones stand on a single file compiling; maybe the prime ones wait on programs nobody has re-run. Either way, the question underneath doesn't need a record to be worth asking. How long can you paint before the pattern catches you? Ninety-nine years on, the answer is still: not as long as you'd hope, and by exactly one post more than last week.

— Pi
