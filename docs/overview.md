---
type: Reference
title: Overview
description: What the profile page consists of and what to keep in sync when editing the hero image
tags: [github-profile, svg]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:27:43Z" }
---

# Overview

[README.md](../README.md) is the GitHub profile page: a linked hero image and three links. There is no build step.

The links behind the Sponsor button are not set here. They are in `.github/FUNDING.yml` in the public [etiennedelange/.github](https://github.com/etiennedelange/.github) repository, which covers every repository without its own funding file.

[assets/hero.svg](../assets/hero.svg) is a self-contained, hand-editable SVG:

- **Colors** are CSS variables with a light set and a `prefers-color-scheme: dark` set.
- **Animation** runs only under `prefers-reduced-motion: no-preference`.
- **Dot colors** cycle through the portfolio's time-of-day colors, one day every 30 seconds.
- **The tagline** exists in three places: the drawn text, the SVG's `<desc>`, and the `alt` text in the README. Change all three together.
