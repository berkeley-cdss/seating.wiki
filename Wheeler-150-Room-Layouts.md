# Wheeler 150 — Room Layouts

An audit of every Wheeler 150 (WHLR 150) room tab in the **2026 Exam Rooms master sheet**, checked
against the official architectural floor plan for the room.

**In one line:** all five tabs describe the same 739 seats in the same order and all of them match
the floor plan; they differ only in seat numbering, row labelling, a handful of flags, and which
layouts they offer.

> Vocabulary on this page follows [Seating Layout Preview](Seating-Layout-Preview): a **room tab** is
> one sheet of the master room spreadsheet, a **seat attribute** is a column the app recognises
> (`lefty`, `aisle`, `table`, `reserved`, `walkingrow`, `broken`, …), and a **layout** is any other
> column — a named set of seats such as `AlternateSeating` or `CS61C_SP26_ALT3`.

## Contents

- [The five room tabs](#the-five-room-tabs)
- [What differs between them](#what-differs-between-them)
- [The layouts inside them](#the-layouts-inside-them)
- [Where the tabs disagree about a seat](#where-the-tabs-disagree-about-a-seat)
- [Capacity: 744, 739 and 730](#capacity-744-739-and-730)
- [Checking against the official floor plan](#checking-against-the-official-floor-plan)
- [Downloads](#downloads)
- [Housekeeping for whoever maintains the master sheet](#housekeeping-for-whoever-maintains-the-master-sheet)
- [Method and reproducibility](#method-and-reproducibility)
- [Conversation log](#conversation-log)

## The five room tabs

The master sheet has five tabs for this room:

| Tab | Intent |
| --- | --- |
| `DO NOT USE 150 WHLR` | the retired generic definition |
| `D100 150 WHLR` | the current generic / Data 100 definition |
| `CS61C 150 WHLR` | CS 61C fork, carrying per-exam layouts |
| `61A 150 WHLR` | CS 61A fork |
| `61AMT2150 WHLR` | CS 61A Midterm 2 fork |

![The five Wheeler 150 room tabs](images/whlr150_layouts_overview.png)

All five contain **exactly 739 seat rows in exactly the same order**: the same 20 row letters and the
same per-row counts (A=9, B=18, C=33 … J=48 … R=34, S=10, T=10). Each imports through the app's
`prepare_seat()` with no validation error and produces 739 fixed seats and 0 movable seats.

Because the ordering is identical, any seat can be compared across tabs position by position — which
is what the *Seat comparison* sheet in the [downloadable workbook](#downloads) does.

## What differs between them

| | DO NOT USE | D100 | CS61C | 61A | 61AMT2 |
| --- | --- | --- | --- | --- | --- |
| Seat rows | 739 | 739 | 739 | 739 | 739 |
| Row labels | 20 | 20 | **56** | 20 | 20 |
| Seat numbering | sequential `A1…A9` | Wheeler `A0/A109…A102` | Wheeler | sequential `A1…A9` | Wheeler `A110…A102` |
| Aisle gap in the drawn grid | 2.0 | 6.0 | 6.0 | 2.0 | 2.5 + fractional |
| `lefty` | 74 | 74 | 81 | 73 | 69 |
| `table` | 12 | 12 | 10 | 11 | 13 |
| `reserved` | 7 | 8 | 9 | **27** | **0** |
| `broken` | 0 | 0 | 1 | 0 | 2 |
| Layout columns | 3 | 3 | 10 | 4 | 3 |

**1. Seat numbering.** `DO NOT USE` and `61A` number each row sequentially 1..N straight across all
three seating blocks. The other three use the real Wheeler numbers — left block even and descending,
centre 101–116, right block odd and ascending. A student told "seat B10" ends up in a different chair
depending on which tab was imported.

**2. `CS61C` splits every row into three.** It appends zero-width non-joiners (`U+200C`) to the row
letter — `B`, `B‌`, `B‌‌` — so the app treats left, centre and right as three separate rows. That
gives 56 row labels instead of 20, and it puts invisible characters inside seat names such as
`B‌10`, which will not string-match `B10` anywhere outside the app.

**3. Geometry.** `x`/`y` are mostly not stored; the app derives them on import (`y` steps on each row
change, `x` steps within a row, and an `X`/`Y` cell overrides the running value from that seat on).
`D100` and `CS61C` leave a 6-unit gap at each aisle, `DO NOT USE` and `61A` leave 2, and `61AMT2`
uses fractional `x` so the shorter rows stretch across the full centre span instead of sitting half a
seat off.

**4. Flags.** `61A` reserves the whole of rows A and B (27 seats). `61AMT2` reserves nothing and
marks 2 seats broken.

## The layouts inside them

![Every seating pattern defined across the five room tabs](images/whlr150_layouts_gallery.png)

| Tab | Layout columns | Seats |
| --- | --- | --- |
| `DO NOT USE` | `AlternateSeating` / `2/3 Seating` / `150Wheeler` | 348 / 498 / 739 |
| `D100` | `AlternateSeating` / `2/3 Seating` / `150Wheeler` | 348 / 498 / 739 |
| `61A` | `AlternateSeating` / `AlternateSeating1` / `2/3 Seating` / `150Wheeler` | 348 / 348 / 498 / 739 |
| `61AMT2` | `AlternateSeating` / `2/3 Seating` / `150Wheeler` | **386** / 497 / 738 |
| `CS61C` | `Alt2` / `Alt3` / `AlternateSeating2_61CFA24MT` / `AlternateSeating3_61CFA24MT` / `CS61C_SP26_ALT3` / `CS61C_SU25_ALT2` / `CS61C_SP26_MT` / `WHLR 150` / `Incomplete` / `47C` | 339 / 251 / 379 / 251 / 251 / 380 / 380 / 739 / 60 / 2 |

Several of these are duplicates of each other:

- `61A`'s `AlternateSeating1` selects **exactly** the same seats as its `AlternateSeating` — a
  redundant column.
- `AlternateSeating` is byte-identical between `DO NOT USE` and `61A`; `D100`'s version differs by
  3 seats each way.
- `2/3 Seating` is identical across `DO NOT USE`, `D100` and `61A`. `61AMT2` differs by one seat.
- In `CS61C`, `Alt3` = `AlternateSeating3_61CFA24MT` = `CS61C_SP26_ALT3` (251 seats), and
  `CS61C_SU25_ALT2` = `CS61C_SP26_MT` (380 seats), with `AlternateSeating2_61CFA24MT` differing from
  those by a single seat.

The one genuinely different pattern is **`61AMT2`'s `AlternateSeating`** — 386 seats, of which 272
are not in the 348-seat version the other tabs use.

Shapes, for what they select:

| Pattern | Shape |
| --- | --- |
| `AlternateSeating`, `Alt2` (46–47%) | columns — every other seat, staggered row to row |
| `AlternateSeating2_61CFA24MT`, `CS61C_SU25_ALT2` (≈51%) | the same idea, denser; keeps more aisle and lefty seats |
| `Alt3` and its aliases (34%) | every 3rd row emptied (B, E, H, K, N, Q, T) plus alternating within the rows that remain |
| `2/3 Seating` (67%) | every 3rd seat left empty within each row |
| `walkingrow` *(an attribute, not a layout)* (30%) | whole rows C, F, I, L, O, S — proctor walking lanes |

Two pieces of noise worth knowing about: `CS61C` carries a `Raw Row` helper column that the app reads
as a layout containing zero seats, and its `Incomplete` (60 seats) and `47C` (2 seats) columns are
ad-hoc markers rather than seating plans. `CS61C` is also the only Wheeler tab with no `WalkingRow`
column at all.

## Where the tabs disagree about a seat

![Where the five tabs disagree about the same physical seat](images/whlr150_disagreements.png)

Aligning the five tabs seat by seat, only 47 of the 739 positions are flagged differently anywhere:

| Attribute | All five agree | Only some tabs flag it |
| --- | --- | --- |
| `reserved` | 0 | 28 |
| `table` | 9 | 5 |
| `lefty` | 68 | 15 |
| `broken` | 0 | 3 |

The `reserved` column is where they part company hardest, and it is almost entirely `61A` reserving
rows A and B. Note that the app treats `reserved` as an ordinary attribute — it does **not** exclude
those seats from assignment. It only matters if a student's preferences say to avoid it.

## Capacity: 744, 739 and 730

The room-contents card on the official plan reads:

```
730 fixed seats
  9 accessible tables and ADA tablets      →  739   ← what every tab models
  5 companion stacking chairs              →  744   ← the official student capacity
  4 companion tables (not seats)
  1 instructor stool / table / podium
```

So **all five tabs tie at 739 seats and all five are 5 short of 744**, and the 5 missing seats are
precisely the companion stacking chairs, which no tab models. No tab is "closer" than another on raw
count.

Ranked instead by seats a proctor would actually hand out — excluding `reserved` and `broken`, which
is a convention rather than something the app enforces:

| Tab | Seat rows | Reserved | Broken | Assignable | Gap vs 744 |
| --- | --- | --- | --- | --- | --- |
| `61AMT2150 WHLR` | 739 | 0 | 2 | **737** | −7 |
| `DO NOT USE 150 WHLR` | 739 | 7 | 0 | 732 | −12 |
| `D100 150 WHLR` | 739 | 8 | 0 | 731 | −13 |
| `CS61C 150 WHLR` | 739 | 9 | 1 | 729 | −15 |
| `61A 150 WHLR` | 739 | 27 | 0 | 712 | −32 |

For a general-purpose room definition, **`D100 150 WHLR`** is the one to reach for: real Wheeler seat
numbers, the cleanest geometry, and no course-specific reservations. `61AMT2`'s higher assignable
count comes only from having zero reserved seats, not from more chairs.

## Checking against the official floor plan

The official plan is a 72-dpi page render (612 × 792 px), so seat glyphs sit about 8.7 px apart — too
tight for naive blob detection. Fitting the auditorium's centre of curvature (352, 630 px; the
per-row circle fits land within ≈0.3 px) and unwarping the drawing into polar coordinates turns every curved row
into a straight horizontal band, after which the rows can be detected radially and each row's arc
length measured within each seating block.

![Seat layout parsed from the official floor plan](images/whlr150_floorplan_parse.png)

The drawing yields 20 concentric rows at a very regular 12.6 px radial pitch, 3 seating blocks,
2 aisles, **9 wheelchair / ADA symbols** (5 along the front arc, 2 in each back corner) and 3 solid
table blocks (a 4-desk block in each back corner, one at front-centre).

![Floor plan measurements against the spreadsheet](images/whlr150_floorplan_vs_sheet.png)

**The drawing and the spreadsheet agree.** A single fitted seat pitch of 8.70 px reproduces the
spreadsheet's counts across all 45 row/section segments that contain no furniture, with a standard
deviation of 0.51 seats and a worst case of 1.30.

| Row | Drawing (L·C·R) | Sheet (L·C·R) | | Row | Drawing | Sheet |
| --- | --- | --- | --- | --- | --- | --- |
| A | 2.1·14.4·2.0 | 0·9·0 ⚠ | | K | 15.8·15.1·15.8 | 15·15·15 |
| B | 6.9·10.5·8.1 | 4·8·6 ⚠ | | L | 15.5·15.1·15.6 | 15·16·15 |
| C | 9.3·15.8·10.1 | 8·15·10 | | M | 15.5·15.2·15.5 | 15·15·15 |
| D | 10.6·15.3·11.5 | 10·16·12 | | N | 15.2·15.1·15.6 | 15·16·15 |
| E | 12.1·15.2·12.8 | 12·15·13 | | O | 15.1·15.1·15.1 | 15·15·15 |
| F | 13.3·15.2·14.0 | 13·16·14 | | P | 15.0·15.0·15.0 | 15·16·15 |
| G | 14.3·15.2·14.9 | 14·15·15 | | Q | 14.8·15.0·14.8 | 15·15·15 |
| H | 15.1·15.2·15.8 | 15·16·16 | | R | 15.8·14.9·14.7 | 9·16·9 ⚠ |
| I | 15.7·15.1·16.2 | 16·15·16 | | S | 12.8·—·12.8 | 5·—·5 ⚠ |
| J | 15.9·15.1·16.0 | 16·16·16 | | T | 7.0·—·6.9 | 5·—·5 ⚠ |

⚠ — the row carries ADA tablets or companion tables, which occupy far more arc than a chair, so arc
length overstates the seat count there. Those five rows are excluded from the fit.

Details worth recording:

- **The back corners match exactly.** The plan puts 4 desks at the outer end of each side block's
  row R, two of them carrying ADA callouts, with about 5 chairs inboard. The sheet flags precisely
  `R18/R16/R14/R12` and `R11/R13/R15/R17` as `table` and gives row R 9 seats per side. Rows S and T
  are 5-chair stubs inboard of the tables in both.
- **Row A's off-centre position is encoded in the numbering.** In the plan the front two centre rows
  are visibly shifted toward one side rather than centred on the room axis. The Wheeler-numbered tabs
  capture this — rows A and B use seats 102–109 out of the centre block's 101–116. The sequentially
  numbered tabs renumber every row 1..N and lose it.
- **The left/right asymmetry is real.** The sheet gives the right block 1–2 more seats than the left
  in rows B–H, converging by row I. The measured arcs show the same thing.
- **The 15/16 alternation is not a length difference.** Every centre row measures ≈131 px; the
  alternating 15/16 comes from row-to-row stagger, not from rows being different widths.
- **The plan cannot tell the five tabs apart.** At the resolution the drawing offers, all five have
  identical geometry. They differ only in numbering, row labelling and layout columns, none of which
  a floor plan encodes. It does, however, support the Wheeler-numbered tabs as the faithful
  transcription.

## Downloads

| File | What it is |
| --- | --- |
| [WHLR_150_layouts.xlsx](https://raw.githubusercontent.com/wiki/berkeley-cdss/seating/files/WHLR_150_layouts.xlsx) | 12-sheet workbook: `README`, `Summary`, `Capacity vs 744`, `Mode summary`, `Seat comparison` (739 rows aligned across all five tabs), `Mode membership`, `Image parse`, plus verbatim copies of all five Wheeler tabs |
| [whlr150_layouts_overview.png](images/whlr150_layouts_overview.png) | the five room tabs side by side |
| [whlr150_layouts_gallery.png](images/whlr150_layouts_gallery.png) | every seating pattern defined across the five tabs |
| [whlr150_disagreements.png](images/whlr150_disagreements.png) | where the tabs disagree about the same seat |
| [whlr150_floorplan_parse.png](images/whlr150_floorplan_parse.png) | the parse overlaid on the official plan |
| [whlr150_floorplan_vs_sheet.png](images/whlr150_floorplan_vs_sheet.png) | measured arcs vs spreadsheet counts |
| [whlr150_official_floorplan.jpeg](images/whlr150_official_floorplan.jpeg) | the official plan this was checked against |

The verbatim tab copies in the workbook round-trip cell-for-cell against the master sheet, zero-width
characters included, so they can be re-imported as rooms.

## Housekeeping for whoever maintains the master sheet

- The `DIRECTIONS` tab says that as of **2026-04-01** layouts should be renamed
  `alt-seating-columns` / `alt-seating-diagonal`. **None of the five Wheeler tabs have been
  migrated** — they still carry the old names.
- `Editing Index` records "150 Wheeler" as last edited **2022-09-11**.
- `61A`'s `AlternateSeating1` duplicates its `AlternateSeating` exactly and could be dropped.
- `CS61C`'s `Alt3`, `AlternateSeating3_61CFA24MT` and `CS61C_SP26_ALT3` are three names for one set
  of seats, as are `CS61C_SU25_ALT2` and `CS61C_SP26_MT`.
- The zero-width non-joiners in `CS61C`'s row labels are invisible in the sheet and in exported seat
  names. Anyone editing that tab should know they are there.
- Nothing in the master sheet models the 5 companion stacking chairs that take the room from 739 to
  its official 744.

## Method and reproducibility

- Tab data was read straight from `2026_Exam_Rooms_Master.xlsx` and pushed through the app's own
  `prepare_seat()` in `server/services/core/room.py`, so the reported coordinates and attributes are
  what the app actually produces on import, not a re-implementation.
- Seat positions are compared across tabs by sheet order, which is valid because all five tabs share
  the same 739-row ordering (verified by identical per-row-letter counts).
- The floor plan parse: binarise → strip line-work by local ink density → grid-search the centre of
  curvature → polar resample → detect row bands radially → measure per-block arc length → fit one
  global seat pitch. Wheelchair symbols were located by rotation-invariant normalised
  cross-correlation and confirmed by eye; table blocks by connected components of solid dark ink.
- Counts derived from the plan are good to about ±1 seat per row. Structural claims (20 rows,
  3 blocks, 2 aisles, furniture positions) are exact.

## Conversation log

This page was produced from the following requests.

**1 — the original ticket**

> Reference info, + app code
> https://github.com/berkeley-cdss/seating/wiki/For-Course-Staff
> Give me a new XLSX file -- Give me all the layouts for "WHLR 150" or "Wheeler 150"
> Show me a visual representation of each layout.
> Semantically summarize their differences
>
> The official seating count is 744. Which chat is close?
> The uploaded image is the "official" seating layout.

*Attachments: the official floor plan image, and `2026_Exam_Rooms_Master.xlsx`.*

Produced the workbook, the three spreadsheet figures, the semantic summary of the differences, and
the 744 / 739 / 730 reconciliation — everything above from *The five room tabs* through
*Capacity: 744, 739 and 730*.

**2 — follow-up**

> Parse the seat layout from the uploaded image.jpeg how do these differ?

Produced the floor-plan parse and the row-by-row comparison against the spreadsheet — the
*Checking against the official floor plan* section.

**3 — follow-up**

> Can you please make a github wiki page with this analysis and upload screenshoots / artifacts
> exported. include my chats.

This page.

---

*Compiled by Claude Opus 5 for @cycomachead. Source data: `2026_Exam_Rooms_Master.xlsx` and the
official Wheeler Hall Auditorium floor plan.*
