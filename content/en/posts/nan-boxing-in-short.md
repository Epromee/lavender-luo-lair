---
title: "NaN-boxing explained in short"
date: 2026-12-21
lastmod: 2026-12-21
draft: false
epigraph: "No epigraph yet"
description: "A small NaN-boxing post born from YouTube comment"
tags:
  - runtime
  - float
---

## Introduction

First, please treat this article as placeholder content, in replacement of an actual placeholder which I find boring.

I have just created this website but it's kind of empty. So I wanted to create a post and decided to pick one of my recent long-read YT comments for that. **I will edit it later and elaborate more, please don't consider it finished yet!**

## "Why would you store a pointer in a floating point mantissa?"

So, I once implicitly mentioned NaN-boxing in YouTube comments when talking about pointers, a random person then asked me: "Why would you store a pointer in a floating point mantissa?"

## Explanation

it's called "NaN-boxing". Say you make a dynamically typed language. You have a variable, you don't know what is stored - is it an object (so a pointer) or a value (float)? Let's assume for simplicity that we only have objects/pointers and floats, so your variable is 64 bits aka 8 bytes but you don't know what kind of 64 bits.

To solve it, you need to store a type tag somewhere. Might need extra 1 byte for that, the whole thing now becomes 9 bytes - it's bad for alignment and CPU caches don't like it.

Could we somehow store both data and tag inside just 64 bits aka 8 bytes? Yes! We take advantage of the two things:
1) NaN in floats have 52 unused mantissa bits with only requirement that those 52 bits can't be all zeros (if mantissa is zero it's +-Infinity and not NaN).
2) Real pointers, despite being 64 bits, actually only use 48 bits.

So we reserve the 48 bits from 52 bit mantissa for the actual data. And we reserve the 4 remaining bits for the type tag, 4 bits is 16 possible options and we say, for example: 0 - unused (just in case of Infinity), 1 - actually float NaN, 2 - it's a pointer; and after that we have 13 more tags for types that we might wanna add (small integers, pointers to interned strings, inline SSO strings etc). We don't need any type tag for floats - the whole thing is a float already!

This is how we store a broad range of dynamic types within merely 8 bytes. It's up to you as a runtime dev though to decide how to interpret the mantissa, my example is very arbitrary

## TODO

Good start for a post (at least as a newbie in blogging - you see, I'm being honest with you 😉), but it needs editing, references and code examples. Please bear with me for a time being
