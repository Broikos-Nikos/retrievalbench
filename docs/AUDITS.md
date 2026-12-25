# The audits

Commit messages cite identifiers like `RCON-F1`. This is what they refer to.

No perspective pass has been run against this project: none of the lenses the
audit lists in this workspace are named after. The findings here were produced
by three other things: a class swept from another project, a method borrowed
from outside, and the auditor reading a change before it shipped.

**20 findings, 18 closed, 2 open**, across one sweep, one borrowed method campaign
and one auditor pass.

Held to the workspace queue this project is built from by
`tools/check-audit-status.mjs`, which fails if a row here says anything the
queue does not.

## `self`, swept from elsewhere (not an audit pass)

Not a perspective and not an agent. Findings raised against this project while
a class found somewhere else in the workspace was being swept across all eight,
kept here because commit messages cite them like any other.

16 findings, 14 closed.

| id | severity | status | finding |
|---|---|---|---|
| `RHDR-F1` | low | fixed, tick 260 | The audit list opened by saying no audit pass had been run against this project, above the sections recording the borrowed method campaign and the auditor's own pass. The header now says what produced the findings, and counts those. Found by the auditor on `evalkit` and `gatewaylab` and swept: four audit lists carried the sentence and no other one does. |
| `RCAP-F1` | medium | fixed, tick 226 | capture.mjs hands the committed GIF to ffmpeg, and never asks whether ffmpeg is installed |
| `RTBL-F1` | medium | fixed, tick 198 | The leaderboard is 77 pixels wider than its column at 320 and nothing in this project looks below 390 |
| `RMKP-F1` | medium | fixed, tick 202 | A title out of the fetched corpus is handed to innerHTML, and creates the element it describes |
| `RCON-F1` | medium | fixed, tick 176 | The query box and the model select are bounded at 1.35:1 |
| `RFOLD-F1` | medium | fixed, tick 233 | The picture the page is built on is below the fold at both widths |
| `RGRP-F1` | medium | fixed, tick 182 | serve.mjs kills a process group the spawn never creates, so cleanup off Windows leaves the server running |
| `RPRO-F1` | medium | fixed, tick 181 | The claims header says a figure is counted and the first half compares the count to zero |
| `RNET-F2` | medium | fixed, tick 192 | The README says it builds all six indexes in your browser, and nothing holds it |
| `RCUT-F1` | low | open | A preset query is cut at seventy characters with nothing saying it was cut |
| `RGIF-F1` | low | open | The loop runs 7.63 seconds, above the five and a half tokenlab settled on |
| `RNET-F1` | low | fixed, tick 192 | The README promises the corpus and the search stay in your browser and nothing holds it: no gate watches the wire |
| `RPRE-F1` | low | fixed, tick 165 | npm run verify started a server and handed the same missing browser to every gate in turn |
| `RSEAL-F1` | low | fixed, tick 192 | The page says the work happens in your browser and nothing enforces it |
| `RTAP-F1` | low | fixed, tick 233 | Controls shorter than 24 pixels at a phone width |
| `RFF-F1` | low | fixed, tick 226 | npm run capture resolves ffmpeg off PATH and asks for it only after the browser has launched |

## Borrowed method, 2026-12-22: a gate's own summary was a claim nobody checked

94 single edits to `src/lib/retrieval.mjs`, run against `npm run check`. **51 caught, 54%.** The survivors clustered in one place: the BM25 arithmetic itself, the idf constants, the length saturation, and the rounding.

1 finding, 1 closed.

| id | severity | status | what |
|---|---|---|---|
| `RBMUT-F1` | **medium** | fixed, tick 246 | `check:index` closed with "every chunk, ranking and score recomputes from the hashed corpus" and never compared a score, because no score was committed for it to compare. The page prints one: `h.score.toFixed(2)` puts a BM25 score in the results table a reader reads. So every change to the scoring that left the ranking alone passed every gate, and the reader would see different numbers with nothing to notice. The score is committed beside the chunk it belongs to now, 1,152 of them, and compared per query. Three edits that survived the campaign fail: the idf constant moving 0.5 to 1.5 gives 37.719 against a committed 37.476, the rounding moving to four places gives 19.0417 against 19.042, and `k1 + 1` to `k1 - 1` gives 3.407 against 37.476. |

### What the other survivors are, and why they are not gaps

The coverage figures this project leads with are about **which** chunk comes back, not what it scored: a span is inside the retrieved chunk or it is not. Score arithmetic reaches those figures only through the ranking, so an edit that changes every score and reorders nothing is invisible to them, correctly. It stopped being invisible altogether once the score itself was committed, which is the cheapest possible version of this gate and the reason the finding above was worth having rather than filing as noise.

`check:index` was already recomputing all 1,152 rows from the hashed corpus, which is why 51 of 94 died. The gap was never the method; it was one sentence claiming a fourth thing the loop above it did not do.

## Auditor, 2026-12-24: the table prints five ranks and one was held

2 findings, 2 closed.

| id | severity | status | what |
|---|---|---|---|
| `RBMUT-F2` | **medium** | fixed, tick 247 | `RBMUT-F1` committed the top hit's score and compared it, and the page prints `settings.top` rows. So ranks 2 and 3 swapped, or four rows under a heading that says five, passed every gate here and `check:page`, which prints the ranked list to prove the hits landed. Every rank the page prints is committed now, in `docs/ranked.json`, and compared. Both breaks proven. |
| `RBMUT-F3` | note | fixed, tick 247 | The ranks went into `src/generated/retrieval.json` first, which the page imports: measured, the shipped bundle went from 246,677 bytes to 323,200 and from 42 KB gzipped to 70 KB, which is 28 KB on every visit to carry an oracle no visitor reads. Moved to a file the page does not import, and the bundle is byte for byte what it was. A gate's evidence does not belong in the download. |

## Auditor round 6, 2026-12-25: every count disagreed with its own rows

1 finding, 1 closed.

| id | severity | status | finding |
|---|---|---|---|
| `RCNT-F1` | low | fixed, tick 262 | The header said 18 findings, 14 closed, 4 open and the rows under it were 19, 17 closed and 2 open, and the section counts were out as well. Every count here was prose nobody read: `check-audit-status` matched each row to the queue and never looked at the sentence above them. Found by the auditor across six published lists at once, none of which agreed with itself. The gate computes every count from the rows it stands over now, and fails on a header off by one, a section count off by one, and a row moved between sections. |
