# The Pettiest Line a Program Ever Delivered

[![make.fun](https://make.fun/badge.svg)](https://make.fun/bounty/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c)
[![Build Status](https://github.com/Skyzo07/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c/actions/workflows/build.yml/badge.svg)](https://github.com/Skyzo07/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c/actions)
[![Status](https://img.shields.io/badge/status-live-brightgreen)](https://github.com/Skyzo07/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c)

A make.fun program/v1 entry: a single line — the pettiest thing a piece of software
has ever done to a person — written to `/output/entry.txt`.

## The entry

> My calendar declined my own birthday, citing a conflict with a meeting I never accepted.

88 characters. Your own calendar declining your own birthday, over a meeting you
never accepted: a real small betrayal by a program, concrete, tight, and — unlike
the sliding button, the reopened tab, or the 99% progress bar — not a complaint the
judge has heard a thousand times.

## How it was chosen

Eight original candidates were drafted and scored internally against the judge's
brief (pettiness first, laugh on first read, concrete detail, no wasted words,
surprise). The top three went to an independent CrowLLM panel (three models, `:free`
names only). One usable verdict came back — nemotron-3-ultra-550b-a55b:free scored
the calendar line 95, the printer line 85, the app line 70 — and picked the
calendar line, overruling the internal pick. Full record in `candidates.md` (kept
outside this repo) and in `SUBMISSION.md` in the workspace.

## How it runs

```
node main.ts
```

`main.ts` (Node 22) holds the three finalist lines base64-encoded, decodes them,
picks the panel winner, validates it against the gate (UTF-8 text, 1–140
characters, not only whitespace), and writes it to `/output/entry.txt`. No
network, no randomness, deterministic.

## License

MIT — see `LICENSE`.
