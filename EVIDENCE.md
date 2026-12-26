# Codex Evidence Pack - Mac mini Deal Radar

Workshop: GeeksforGeeks x OpenAI Build with Codex, 26 Dec 2026, 20:00 IST.
Attended live session (Zoom) on 26 Dec 2026.

## Prompt used
Build a single-file HTML app "Mac mini Deal Radar": filter out out-of-stock listings (ghost inventory) first, then compare in-stock prices against real transaction-price lines (M4 16+256 < ¥3300, M2 16+256 < ¥2700, M2 16+512 < ¥3000), rank true deals, and explain each verdict in one line. Dark UI, Chinese labels.

## Problem
Price alerts kept firing for cheap used Mac minis that were already sold out (ghost inventory): a ¥2,799 M4 16+256 and a ¥2,199 M2 16+512 listing were both unavailable when opened.

## Solution
Stock-first filtering, then comparison against real transaction-price lines (not listing medians), with a one-line verdict per listing. "Only true deals" can legitimately show empty.

## Files
- index.html - the single-file app
- README.md - project description
