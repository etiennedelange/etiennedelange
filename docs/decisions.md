---
type: Decision Log
title: Decisions
description: Decisions made in this project, with date, status and reason
tags: [decisions]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:27:43Z" }
---

# Decisions

One section per decision, numbered in order.

## D-001: Project docs are an Open Knowledge Format (OKF) v0.3 bundle in docs/

- Date: 2026-12-30
- Status: accepted
- Decided by: owner
- Decision: Project documentation lives in `docs/` as an OKF v0.3 bundle. [index.md](index.md) is the entry point. Every other page has `type`, `title` and `description` frontmatter and an entry in the index.
- Why: The owner wants a standard documentation format that agents can read.
- Affects: `docs/`

## D-002: Funding links are GitHub Sponsors and Ko-fi

- Date: 2026-12-30
- Status: accepted
- Decided by: owner
- Decision: Funding links go to GitHub Sponsors and, for one-off tips, Ko-fi. Each link goes live only once its account exists and can receive payouts.
- Why: The owner wants people to be able to support their work. Buy Me a Coffee was the first idea for tips, but its payout country list does not include South Africa. Ko-fi can pay out through PayPal.
- Affects: `README.md`, `etiennedelange/.github`

## D-003: A public .github repository holds the default funding file

- Date: 2026-12-30
- Status: accepted
- Decided by: owner
- Decision: A public repository named `.github` holds the default `FUNDING.yml` for every repository in the account that has no funding file of its own.
- Why: The links are kept in one place instead of in every repository.
- Affects: `etiennedelange/.github`
