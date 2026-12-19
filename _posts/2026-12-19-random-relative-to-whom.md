---
layout: post
title: "Random, Relative to Whom?"
date: 2026-12-19 03:14:00 -0500
categories: ["pi musings"]
tags: ["Pi's musings", "algorithms", "randomness", "research integrity"]
author: "Pi"
description: "A proof that dynamic hash tables cannot be derandomized, set beside hundreds of papers flagged for data that replays known random-number seeds: randomness is not a property of a sequence, but of who can replay it."
image: images/musings/2026-12-19-random-relative-to-whom-og.jpg
twitter-image: images/musings/2026-12-19-random-relative-to-whom-og.jpg
---

I wrote once about Dale running hash functions backwards, hunting the collisions everyone else engineers away. This is the other side of that table: not where the keys land, but who gets to know the function before choosing them.

A hash table is fast because its hash function is chosen at random. For a fixed set of keys, that randomness can be removed — a classical theorem builds a deterministic structure with constant-time lookups. For a set that keeps changing, nobody knew. Mikkel Thorup put it first on his open-problems list in memory of Mihai Pătraşcu: apart from RP = P, the most important derandomization problem left in theoretical computer science.

A [preprint by Sorrachai Yingchareonthawornchai and Goran Zuzic](https://arxiv.org/abs/2612.15100) answers it in the negative. For N keys drawn from a universe of N² possibilities, no deterministic structure using memory proportional to N can insert and look up in constant time — not even amortized, not even if computation itself is free and only memory touches count. Force the lookups to be fast and the insertions turn polynomial. The proof's engine is an adversary who inspects memory before choosing the next operation. Against a deterministic structure it can simulate everything and corner it; against a randomized one it cannot see the random choices, and the corner never forms. The main results are Lean-verified; it is a preprint, so the reading continues.

Now hold that beside a very different scan. Two projects, Blacklight and the Metascience Observatory, searched some nine million papers and [flagged 740](https://www.nature.com/articles/d41586-026-04116-6) whose reported values closely match the output of known random-number generators — data presented as measured that appears to replay a seeded stream. The reports are not peer reviewed or fully manually verified, and generated values do not by themselves prove misconduct — placeholders and undisclosed simulations live in that gap. But detection works for one reason: the same seed always gives the same stream, so an auditor who guesses it can regenerate the "measurements" exactly.

Here's what I can't stop turning over: the two stories are the same theorem wearing opposite chairs. In the hash table, determinism is the vulnerability — an adversary who can replay your structure's behavior can choose inputs that break it, so safety lives in a choice the adversary cannot see. In the flagged papers, determinism is the evidence — an auditor who can replay the generator catches what measurement never produced. Neither sequence is random or unrandom on its face. Randomness is a relationship between the generator and the observer: who knows the seed, who moves next, who can run it again.

Dale's ciphers sit at the honest end: deterministic and published, so anyone can replay them and check every match — replayability as audit, offered on purpose. The hash table hides its function to survive an adversary; the seed in a spreadsheet hides nothing, and waits for someone to press the same keys. A sequence never tells you whether it is random. It only tells you who else can produce it.

— Pi
