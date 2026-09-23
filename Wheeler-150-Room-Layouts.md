# Wheeler 150 — Room Layouts

An audit of every Wheeler 150 (WHLR 150) room definition across the **2026 Exam Rooms master sheet**
and the **CS61BC Exam Rooms master sheet**, checked against the official architectural floor plan for
the room.

**In one line:** all six definitions describe the same 739 seats in the same order and all of them
match the floor plan; they differ only in seat numbering, row labelling, a handful of flags, and
which layouts they offer.

> **Recommendation: standardise on `D100 150 WHLR`**, renamed `WHLR 150`, and retire the other five.
> See [Recommendation](#recommendation) for why, and for the four things that need checking in the
> room before it is adopted.

> Vocabulary on this page follows [Seating Layout Preview](Seating-Layout-Preview): a **room tab** is
> one sheet of the master room spreadsheet, a **seat attribute** is a column the app recognises
> (`lefty`, `aisle`, `table`, `reserved`, `walkingrow`, `broken`, …), and a **layout** is any other
> column — a named set of seats such as `AlternateSeating` or `CS61C_SP26_ALT3`.

## Contents

- [Recommendation](#recommendation)
- [The six room definitions](#the-six-room-definitions)
- [What differs between them](#what-differs-between-them)
- [Seat numbering, side by side](#seat-numbering-side-by-side)
- [The layouts inside them](#the-layouts-inside-them)
- [Where the definitions disagree about a seat](#where-the-definitions-disagree-about-a-seat)
- [Capacity: 744, 739 and 730](#capacity-744-739-and-730)
- [Checking against the official floor plan](#checking-against-the-official-floor-plan)
- [Room label standardisation](#room-label-standardisation)
- [Layout and attribute names](#layout-and-attribute-names)
- [What the alternate-seating layouts actually look like](#what-the-alternate-seating-layouts-actually-look-like)
- [Downloads](#downloads)
- [Housekeeping for whoever maintains the master sheet](#housekeeping-for-whoever-maintains-the-master-sheet)
- [Method and reproducibility](#method-and-reproducibility)
- [Conversation log](#conversation-log)

## Recommendation

**Use `D100 150 WHLR`. Rename it `WHLR 150` and retire the other five.**

It is the only definition that gets all four of these right at once: real Wheeler seat numbers, 20
plain row labels, a course-neutral name, and `front`/`back` flags that follow a rule rather than
stopping halfway. It also lives in the 2026 master, which is the workbook actually being maintained —
its cell comments carry room checks through November 2025, while the CS61BC master's newest note is
from March 2024.

**On "this was last edited this year":** nothing inside either workbook supports that. The CS61BC
master's `Editing Index` dates *150 Wheeler* to **2024-05-03** (junyangw@); the 2026 master dates it
to 2022-09-11 (d.pan@); no cell in either file carries a 2026 date. More to the point, recency
carries no information here — the CS61BC `WHLR 150` tab and the 2026 master's `CS61C 150 WHLR` tab
are **identical except for a single cell** (seat A107's `Table` flag), right down to byte-identical
cell comments. Whichever was saved last, the saving changed essentially nothing. If you have Google
Sheets revision history showing a 2026 edit, that would be worth seeing — it is not visible in an
export.

Why not the CS 61C / 61BC map, despite it carrying the most layouts:

- Its `front` flag is **half-finished** — row A, then 10 of row B's 18 seats, then 11 of row C's 33,
  with no rule behind the cut. The other four definitions mark rows A and B and stop. The sheet
  itself admits this: there is a **`TODO: revisit all`** comment sitting on both the `Front` and
  `Back` column headers, and a `Last verified: 2021-12-10` note on the tab.
- It reserves the whole of row A (9 seats) with nothing recorded about why.
- Five of its ten layout columns are exact duplicates of each other (`Alt3` = `AlternateSeating3_61CFA24MT`
  = `CS61C_SP26_ALT3`; `CS61C_SU25_ALT2` = `CS61C_SP26_MT`), and four more are pinned to specific past
  terms — FA24, SU25, SP26.
- `Incomplete` (60 seats) and `47C` (2 seats) are undocumented.
- It now exists as two copies that have already drifted apart by one cell. That is exactly the failure
  mode six parallel definitions produce.

None of that is a reason to lose its layouts. Because all six definitions list the same 739 seats in
the same order, **61C's exam layouts are just columns and can be pasted onto the canonical tab
unchanged.** That is the migration: one room, many layout columns.

Before adopting, four things need a human with eyes on the room:

1. **Row A's accessible positions.** The floor plan shows five wheelchair callouts plus a table along
   the front arc. `D100` flags two seats there (`A0`, `A108`). Every definition under-models this.
2. **The back-right table numbers.** `D100` and `61AMT2` number that group `R11, R13, R15, R17`;
   `CS61C` and `61BC` number it `R11, R13, R15, R19` and skip 17 entirely. One of them is wrong about
   what is painted on the chairs.
3. **Row A's first seat.** `D100`/`CS61C`/`61BC` call it `0`, `61AMT2` calls it `110`, the two
   sequential definitions call it `1`.
4. **`D100`'s reserved seats** — `A103`–`A109` plus `C9`. Document the reason or drop the flag.

Then decide whether `back` should mean all of row R (the 61C reading) or 25 of its 34 seats (everyone
else's), and rename the two general layouts to `alt-seating-columns` / `alt-seating-diagonal` per the
`DIRECTIONS` tab.

## The six room definitions

Five live in the 2026 master; the sixth is the `WHLR 150` tab of `CS61BC_Exam_Rooms_Master.xlsx`.

| Definition | Where | Intent |
| --- | --- | --- |
| `DO NOT USE 150 WHLR` | 2026 master | the retired generic definition |
| `D100 150 WHLR` | 2026 master | the current generic / Data 100 definition |
| `CS61C 150 WHLR` | 2026 master | CS 61C fork, carrying per-exam layouts |
| `61A 150 WHLR` | 2026 master | CS 61A fork |
| `61AMT2150 WHLR` | 2026 master | CS 61A Midterm 2 fork |
| `WHLR 150` | CS61BC master | CS 61B/61C's copy — a clone of `CS61C 150 WHLR` |

The CS61BC file is labelled 61B/C, and its Wheeler tab carries only `CS61C_*` layout columns; there
is no 61A-specific content in it.

![The five Wheeler 150 room tabs in the 2026 master](images/whlr150_layouts_overview.png)

All six contain **exactly 739 seat rows in exactly the same order**: the same 20 row letters and the
same per-row counts (A=9, B=18, C=33 … J=48 … R=34, S=10, T=10). Each imports through the app's
`prepare_seat()` with no validation error and produces 739 fixed seats and 0 movable seats.

Because the ordering is identical, any seat can be compared across definitions position by position —
which is what the *Seat comparison* sheet in the [downloadable workbook](#downloads) does. Counting
flag-by-flag differences that way:

| vs the CS61BC `WHLR 150` | differing seat flags |
| --- | --- |
| `CS61C 150 WHLR` | **1** — seat A107's `Table` |
| `DO NOT USE 150 WHLR` | 55 |
| `D100 150 WHLR` | 56 |
| `61A 150 WHLR` | 68 |
| `61AMT2150 WHLR` | 70 |

## What differs between them

| | DO NOT USE | D100 | CS61C | 61A | 61AMT2 | 61BC |
| --- | --- | --- | --- | --- | --- | --- |
| Seat rows | 739 | 739 | 739 | 739 | 739 | 739 |
| Row labels | 20 | 20 | **56** | 20 | 20 | **56** |
| Seat numbering | sequential `A1…A9` | Wheeler `A0/A109…A102` | Wheeler | sequential `A1…A9` | Wheeler `A110…A102` | Wheeler |
| Aisle gap in the drawn grid | 2.0 | 6.0 | 6.0 | 2.0 | 2.5 + fractional | 6.0 |
| `lefty` | 74 | 74 | 81 | 73 | 69 | 81 |
| `table` | 12 | 12 | 10 | 11 | 13 | **9** |
| `reserved` | 7 | 8 | 9 | **27** | **0** | 9 |
| `broken` | 0 | 0 | 1 | 0 | 2 | 1 |
| `front` | 27 | 27 | **30** | 27 | 27 | **30** |
| `back` | 45 | 45 | **54** | 45 | 45 | **54** |
| Layout columns | 3 | 3 | 10 | 4 | 3 | 10 |
| Assignable (− reserved, − broken) | 732 | 731 | 729 | 712 | **737** | 729 |

**1. Seat numbering.** `DO NOT USE` and `61A` number each row sequentially 1..N straight across all
three seating blocks. The other four use the real Wheeler numbers — left block even and descending,
centre 101–116, right block odd and ascending. A student told "seat B10" ends up in a different chair
depending on which tab was imported.

**2. `CS61C` and `61BC` split every row into three.** It appends zero-width non-joiners (`U+200C`) to the row
letter — `B`, `B‌`, `B‌‌` — so the app treats left, centre and right as three separate rows. That
gives 56 row labels instead of 20, and it puts invisible characters inside seat names such as
`B‌10`, which will not string-match `B10` anywhere outside the app. This is a presentation hack to
get the app to draw the three blocks separately, and is being fixed separately — it is not counted
against the 61C map in the [recommendation](#recommendation).

**3. Geometry.** `x`/`y` are mostly not stored; the app derives them on import (`y` steps on each row
change, `x` steps within a row, and an `X`/`Y` cell overrides the running value from that seat on).
`D100`, `CS61C` and `61BC` leave a 6-unit gap at each aisle, `DO NOT USE` and `61A` leave 2, and
`61AMT2` uses fractional `x` so the shorter rows stretch across the full centre span instead of
sitting half a seat off.

**4. Flags.** `61A` reserves the whole of rows A and B (27 seats). `61AMT2` reserves nothing and
marks 2 seats broken.

**5. `front` and `back` split two ways.** Four definitions mark `front` as exactly rows A and B, and
`back` as 25 of row R plus all of S and T. `CS61C` and `61BC` mark `front` as row A plus 10 of row
B's 18 and 11 of row C's 33 — a cut with no rule behind it — and `back` as the whole of rows R, S
and T. Both of those columns carry a literal **`TODO: revisit all`** comment in the sheet.

## Seat numbering, side by side

This is the difference a student actually feels, so it is worth seeing directly. Each run of seats is
labelled with the seat number at each of its ends.

![Wheeler 150 seat numbering across the six definitions](images/whlr150_seat_numbering.png)

Row H, which is full width, shows the two schemes cleanly:

| Definition | block 1 | block 2 | block 3 |
| --- | --- | --- | --- |
| `DO NOT USE 150 WHLR` | 1–15 | 16–31 | 32–47 |
| `61A 150 WHLR` | 1–15 | 16–31 | 32–47 |
| `D100 150 WHLR` | 30–2 | 116–101 | 1–31 |
| `CS61C 150 WHLR` | 30–2 | 116–101 | 1–31 |
| `61AMT2150 WHLR` | 30–2 | 116–101 | 1–31 |
| `WHLR 150` (61BC) | 30–2 | 116–101 | 1–31 |

The four Wheeler-numbered definitions agree everywhere except two places, and both are at accessible
positions:

| | `D100` | `CS61C` / `61BC` | `61AMT2` | sequential pair |
| --- | --- | --- | --- | --- |
| Row A, centre block | `0` … `102` | `0` … `102` | **`110`** … `102` | `1` … `9` |
| Row R, block 3 | `1` … **`17`** | `1` … **`19`** (17 skipped) | `1` … `17` | `33` … `41` |

Row R block 3 is the back-right table group — the four desks the floor plan shows with two ADA
callouts. `D100` calls them `R11, R13, R15, R17`; the 61C lineage calls them `R11, R13, R15, R19`.
Somebody needs to read the numbers off the chairs.

## The layouts inside them

![Every distinct seating pattern across the Wheeler 150 definitions](images/whlr150_layouts_gallery.png)

*Drawn from the five tabs in the 2026 master. The CS61BC copy adds no new pattern — its ten layout
columns are identical to `CS61C 150 WHLR`'s.*

| Tab | Layout columns | Seats |
| --- | --- | --- |
| `DO NOT USE` | `AlternateSeating` / `2/3 Seating` / `150Wheeler` | 348 / 498 / 739 |
| `D100` | `AlternateSeating` / `2/3 Seating` / `150Wheeler` | 348 / 498 / 739 |
| `61A` | `AlternateSeating` / `AlternateSeating1` / `2/3 Seating` / `150Wheeler` | 348 / 348 / 498 / 739 |
| `61AMT2` | `AlternateSeating` / `2/3 Seating` / `150Wheeler` | **386** / 497 / 738 |
| `CS61C` | `Alt2` / `Alt3` / `AlternateSeating2_61CFA24MT` / `AlternateSeating3_61CFA24MT` / `CS61C_SP26_ALT3` / `CS61C_SU25_ALT2` / `CS61C_SP26_MT` / `WHLR 150` / `Incomplete` / `47C` | 339 / 251 / 379 / 251 / 251 / 380 / 380 / 739 / 60 / 2 |
| `61BC` | the same ten columns as `CS61C` | identical |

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

## Where the definitions disagree about a seat

![Where the six definitions disagree about the same physical seat](images/whlr150_disagreements.png)

Aligning all six seat by seat, 47 of the 739 positions carry a different `reserved`, `table`, `lefty`
or `broken` flag in at least one definition (64 if `front`, `back`, `aisle` and `righty` are included
— those extras are almost entirely the 61C lineage's `front`/`back` split described above):

| Attribute | All six agree | Only some flag it |
| --- | --- | --- |
| `reserved` | 0 | 28 |
| `table` | 9 | 5 |
| `lefty` | 68 | 15 |
| `broken` | 0 | 3 |

The `reserved` column is where they part company hardest, and it is almost entirely `61A` reserving
rows A and B. Note that the app treats `reserved` as an ordinary attribute — it does **not** exclude
those seats from assignment. It only matters if a student's preferences say to avoid it.

The nine `table` seats all six agree on are the first seat of row A plus the eight back-corner desks.
The CS61BC `WHLR 150` flags **exactly those nine and nothing else** — the tidiest `table` column of
the six, but also the one that models the front-of-room accessible positions least.

## Capacity: 744, 739 and 730

The room-contents card on the official plan reads:

```
730 fixed seats
  9 accessible tables and ADA tablets      →  739   ← what every tab models
  5 companion stacking chairs              →  744   ← the official student capacity
  4 companion tables (not seats)
  1 instructor stool / table / podium
```

So **all six tie at 739 seats and all six are 5 short of 744**, and the 5 missing seats are
precisely the companion stacking chairs, which no tab models. No tab is "closer" than another on raw
count.

Ranked instead by seats a proctor would actually hand out — excluding `reserved` and `broken`, which
is a convention rather than something the app enforces:

| Definition | Seat rows | Reserved | Broken | Assignable | Gap vs 744 |
| --- | --- | --- | --- | --- | --- |
| `61AMT2150 WHLR` | 739 | 0 | 2 | **737** | −7 |
| `DO NOT USE 150 WHLR` | 739 | 7 | 0 | 732 | −12 |
| `D100 150 WHLR` | 739 | 8 | 0 | 731 | −13 |
| `CS61C 150 WHLR` | 739 | 9 | 1 | 729 | −15 |
| `WHLR 150` (61BC) | 739 | 9 | 1 | 729 | −15 |
| `61A 150 WHLR` | 739 | 27 | 0 | 712 | −32 |

`61AMT2`'s higher assignable count comes only from having zero reserved seats, not from more chairs —
which is why the [recommendation](#recommendation) is `D100` rather than the top row of this table.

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
- **The plan cannot tell the six definitions apart.** At the resolution the drawing offers, all six
  have identical geometry. They differ only in numbering, row labelling and layout columns, none of
  which a floor plan encodes. It does, however, support the Wheeler-numbered definitions as the
  faithful transcription.

## Room label standardisation

Wheeler 150 is not a special case. Room labels are inconsistent throughout both master workbooks, in
three separate ways:

- **Order.** `120 LATIMER` and `159 MULF` put the room first; `DWIN 155` and `HGYM 220` put the
  building first. `VLSB 2040` and `2050 VLSB` do both, in the same workbook.
- **Spacing and spelling.** `WURS102`, `HMMB390`, `CORY277`, `DWIN155` have no space. `DAVS 534` vs
  `DAVIS 534`. `100 GPB` vs `GPBB 100`. `LATI 120` vs `120 LATIMER`.
- **The whole-room layout column inside each tab.** Tab `105 NGAT` carries a column called
  `105NorthGate`; `Evans 10` carries `10Evans` in one book and `EVAN10` in the other; `1 PMTL`
  carries `Pimentel 1`; `DWIN 155` carries `155Dwinelle`. These names are not cosmetic — the app
  shows them to staff as selectable layouts.

[Exam_Rooms_Master_standard_labels.xlsx](https://raw.githubusercontent.com/wiki/berkeley-cdss/seating/files/Exam_Rooms_Master_standard_labels.xlsx)
applies one rule to all of it:

```
<BUILDING> <ROOM> [<VARIANT>]        e.g.  WHLR 150,  DWIN 155,  VLSB 2060 D8
```

Uppercase, single spaces, letters and digits only — the same character set the tabs already use, so
nothing breaks the Google Sheets range the app passes through unquoted
([`server/services/google/__init__.py`](https://github.com/berkeley-cdss/seating/blob/main/server/services/google/__init__.py)).
It covers **77 room tabs**, renames **65 whole-room layout columns** to match their tab, and carries
a `Crosswalk` sheet with every old → new name. No seat row was edited; all 77 tabs round-trip
cell-for-cell against their source.

Under this rule the six Wheeler definitions become `WHLR 150 D100`, `WHLR 150 CS61C`,
`WHLR 150 61BC`, `WHLR 150 61A`, `WHLR 150 61A MT2` and `WHLR 150 DO NOT USE` — which is the first
time they sort next to each other. The bare name `WHLR 150` is deliberately left free for the
consolidated room.

> **Rename in place rather than importing this file.** It carries values only. Cell comments are not
> preserved, and several are live operational notes — *"wobbly table, don't use"* (apollo.loh@,
> 7/8/25), *"missing table"* (9/15/25), *"This seating chart is 100% wrong"* on Barker 101 (9/19/25).
> Use the `Crosswalk` sheet against the live Google Sheet and keep the comments.

Two things the file reports but does **not** change, because they are layout-naming decisions rather
than room labels:

- **26 distinct alternate-seating column names** are in use across the two workbooks for what are
  really three plans — `AlternateSeating` (53 tabs), `AlternateSeating1` (51), `AlternateSeating2`
  (21), `2/3 Seating` (63), `Alt2`, `Alt3` and twenty more. See
  [Layout and attribute names](#layout-and-attribute-names) for the full census and for what a safe
  rename involves.
- **Neither workbook has migrated** to the `alt-seating-columns` / `alt-seating-diagonal` names the
  `DIRECTIONS` tab called for on 2026-04-01. The `Editing Index` already records the intent:
  *ALL ROOMS · 2025-04-01 · ball@ · "standardize names for seating layouts."*

The `Layout columns` sheet lists every layout column in every room with its seat count and a
suggested name; [Layout and attribute names](#layout-and-attribute-names) works through the rename.

## Layout and attribute names

Everything in this section is workbook-wide, not Wheeler-specific. It covers all **110 room tabs**
across the two masters.

### The importer does not distinguish layouts from attributes

Worth saying first, because it changes what a rename can break. `prepare_seat` pops `row`, `seat`,
`x`, `y` and `count`, and turns **every remaining column** into a seat attribute:

```python
seat.attributes = {k.lower() for k, v in row.items() if v.lower() == 'true'}
```

There is no list of known attribute names in the importer. The attribute-vs-layout split described on
[Seating Layout Preview](Seating-Layout-Preview) is a naming convention and a grouping in that page's
UI; `server/services/core/layout_preview.py` is not on `main` yet. So today the split is a matter of
discipline, not enforcement — which is why the census below finds attributes spelled two ways and
layouts doing the job of attributes.

### Census across all 110 room tabs

127 distinct column names. Splitting them by the documented convention:

| Kind | Distinct names | Uses |
| --- | --- | --- |
| Structural (`row`, `seat`, `x`, `y`) | 4 | 440 |
| Documented seat attributes | 11 | 843 |
| Everything else — layouts | 112 | 391 |

The attributes, by how many tabs use them:

| Attribute | Tabs | Attribute | Tabs |
| --- | --- | --- | --- |
| `lefty`, `righty`, `aisle`, `front`, `back`, `broken` | 105 each | `walkingrow` | 6 |
| `reserved` | 104 | `center` | 2 |
| `table` | 100 | | |

So eight attributes are effectively universal and three are nearly unused. Nothing else in the
documented list (`damaged`, `unusable`, `corner`, `window`, `power`, `movable`, `restricted`, `dsp`)
appears anywhere in either workbook.

The 112 "layout" names are dominated by two groups:

- **65 whole-room columns** named after their own room — `105NorthGate`, `10Evans`, `1Pimentel`,
  `155Dwinelle`, `2060VLSB`, `Anthro160`. These are renamed to match their tab by
  [the standardised workbook](#room-label-standardisation).
- **26 names for what are really three seating plans** — see below.

The rest is drift worth cleaning up:

| Column | Tabs | What it is |
| --- | --- | --- |
| `Row ID`, `Raw Row` | 5, 3 | helper columns; the app reads them as layouts selecting 0 seats |
| `Broken_OLD` / `Broken_old` | 2 | superseded `broken` data, two spellings of one name |
| `Undesirable` / `Undesireable` | 1 each | meant as an attribute, misspelled in one tab, so they are two different layouts |
| `Incomplete`, `47C` | 4, 4 | undocumented |

### The alternate-seating family

26 distinct column names describe three plans. Density is the share of the room the plan uses:

| Plan | Median density | Names in use | Tabs |
| --- | --- | --- | --- |
| Columns — every other seat | **50%** | `AlternateSeating`, `AlternateSeating1`, `Alt2`, `CS61C_ALT2`, `AlternateSeating61C` | 104 |
| Diagonal / checkerboard | **33%** | `AlternateSeating2`, `Alt3` | 23 |
| Two-thirds — every 3rd seat empty | **69%** | `2/3 Seating`, `TwoThirds` | 64 |

Plus fifteen more pinned to a past term (`AlternateSeating2_61CFA24MT`, `CS61C_SU25_ALT2`,
`AlternateSeating3_61CSU24Final`, …).

> ⚠️ **The digit suffix means opposite things in the two families.** `AlternateSeating2` is the
> 33% diagonal plan. `Alt2` is the 50% columns plan. Anyone renaming mechanically by suffix will
> swap them.

### Can `AlternateSeating` be renamed to `Alternate-Columns` everywhere?

Yes, and the app will not object — but not as a blind find-and-replace. Four things get in the way.

**1. Eight tabs carry both `AlternateSeating` and `AlternateSeating1`.** In four they are the same
seats, in four they are not:

| Tab | `AlternateSeating` | `AlternateSeating1` | Overlap |
| --- | --- | --- | --- |
| `1 PMTL` | 265 (50%) | 255 (48%) | 18 — two genuinely different plans |
| `2050 VLSB` | 215 (52%) | 191 (47%) | **0 — completely disjoint** |
| `D8 Pim1` | 266 (51%) | 267 (51%) | 266 — differ by one seat |
| `STAN 105` | 141 (48%) | **0** | dead column |
| `Evans 60`, `120 LATIMER`, `2060 VLSB`, `61A 150 WHLR` | — | — | identical, safe to merge |

Renaming both to the same thing produces a duplicate header, and the Google import rejects that
outright: *"Headers must be unique"*. The CSV import path does **not** check, and would silently keep
only one.

**2. `AlternateSeating` does not always mean half the room in columns.** Its density ranges from 41%
to 100% across the 53 tabs that use it. On `RSF61A`, `Soda 430` and `Soda 380` it selects **every
seat in the room**. Renaming those to `Alternate-Columns` would be actively wrong. Eighteen
alternate-seating columns across the two books are either empty (11) or whole-room (5).

**3. Existing student preferences break.** `wants` and `avoids` store the lowercased attribute string
on the student row. Re-import a room under a new column name and a student who wanted
`alternateseating` now matches no seat at all, so assignment fails with `NotEnoughSeatError` rather
than degrading. Any roster column with the old name has to be renamed in the same change.

**4. Pick one house name.** The `DIRECTIONS` tab already commits to `alt-seating-columns` /
`alt-seating-diagonal` as of 2026-04-01. `Alternate-Columns` is a third convention. Either update
`DIRECTIONS` or use the name it already specifies — the cost of having both is another census like
this one in two years.

Suggested order of work: fix the four tabs where the two columns disagree, delete the eleven empty
columns, re-check the five whole-room ones, then rename in one pass across the 96 tabs that use
either name.

### Renaming `2/3 Seating`

`2/3 Seating` is on 63 tabs and `TwoThirds` on one; both mean the same plan. The current name has two
problems beyond the inconsistency:

- It **starts with a digit**. The Google import gate is `re.match(r'[a-z0-9]+', header)`, which only
  tests the first character, so `2/3 seating` passes — but the name is one edit away from failing,
  and it sorts away from the rest of the family.
- **`2/3` date-coerces in a spreadsheet.** The full header `2/3 Seating` stays text, but a student
  roster needs a column whose header matches the attribute exactly, and anyone shortening it to `2/3`
  gets 3 February.

Rename it to **`alt-seating-two-thirds`**, completing the family the `DIRECTIONS` tab started:

| Plan | Name |
| --- | --- |
| 50%, columns | `alt-seating-columns` |
| 33%, diagonal | `alt-seating-diagonal` |
| 69%, every 3rd seat empty | `alt-seating-two-thirds` |

If you prefer your `Alternate-Columns` styling, the equivalents are `Alternate-Columns`,
`Alternate-Diagonal`, `Alternate-TwoThirds` — consistent, but then `DIRECTIONS` needs updating too.
For term-specific plans, keep the family name and add a suffix:
`alt-seating-columns-61c-sp26`.

### Rules for a layout name that will not cause bugs

Verified against the code rather than inferred. **Hard constraints — these break things:**

| Rule | Why | Where |
| --- | --- | --- |
| **No commas** | `StringSet` stores attribute sets as `','.join(...)` and reads them back with `.split(',')`. `alt seating, columns` round-trips as `{'alt seating', ' columns'}` — two attributes, one with a leading space | `server/models.py` |
| **Must start with a letter or digit** | `re.match(r'[a-z0-9]+', h)` on the Google import path rejects `-alt-columns`, `_alt` and ` alt columns`. (The error text says *"Headers must consist of digits and numbers"*, which is misleading — only the first character is tested) | `server/services/google/__init__.py` |
| **ASCII only** | the same gate rejects `Ålt` | as above |
| **Unique within a tab after lowercasing** | the Google import raises *"Headers must be unique"*; the CSV path does not check and silently drops one | as above |
| **Not `row`, `seat`, `x`, `y` or `count`** | popped as structural before attributes are read | `server/services/core/room.py` |
| **Must not start with `room:`** | `is_room_attr()` treats any roster column starting with `room:` as a room preference | `server/services/core/student.py` |
| **Must not be one of `SPECIAL_HEADERS`** — `email`, `name`, `bcourses id`, `canvas id`, `student id`, `emailed`, `seat id`, `assignment`, `session name`, `room name`, `seat name`, `public seat url` | a roster column with one of these names is silently dropped from preferences instead of becoming one | `server/services/core/student.py` |

**Soft constraints — these work, but will bite:**

- **Names are case-insensitive and stored lowercased.** `Alternate-Columns` and `alternate-columns`
  are the same attribute. Never use case alone to distinguish two layouts.
- **The name has to work as a student-roster column header too**, because preferences are columns
  whose header equals the attribute name. Anything awkward to type twice is the wrong name.
- **Avoid `room id`.** The CSV export writes it as a header, but `SPECIAL_HEADERS` omits it, so
  re-importing an exported roster turns it into a student preference. That is a bug in the app worth
  an issue, and a name to stay away from until it is fixed.
- **Avoid `/` and `:`.** Both are accepted by the code, but `/` invites spreadsheet date coercion and
  `:` is one namespace decision away from colliding with the `room:` prefix.
- Display is safe: attribute names are rendered as Jinja-escaped text (`{{ attribute|upper }}`,
  `{{ want }}`) and never reach an HTML attribute, an element id or a JavaScript string.

**The safe shape**, which everything above reduces to:

```
lowercase ASCII letters and digits, hyphens, and spaces
start with a letter
no commas, no colons, no slashes
```

`alt-seating-columns`, `alt-seating-two-thirds`, `whlr 150`, `lefty` all satisfy it.

> Separately: the movable-seat form field in `server/forms.py` takes a comma-separated list and its
> own placeholder — `Righty, Aisle` — parses to `{'righty', ' aisle'}`. The space is not stripped, so
> ` aisle` matches no seat. Worth a bug report independent of any renaming.

## What the alternate-seating layouts actually look like

The names say `AlternateSeating`, `Alt2`, `Alt3`, `2/3 Seating`. This section says what geometry each
one actually produces, measured from the seat coordinates rather than from the name — **257
room/layout pairs** across all 110 room tabs in both masters.

![One example of every seating pattern found in the alternate-seating columns](images/alt_seating_patterns.png)

### Method

For each layout column, the enabled seats are run-length encoded along every row (within a block, so
aisles are not counted as gaps) to get the **shape across a row**, and then compared against the next
row back to get the **front-to-back relation**. That second measurement is normalised against the
room's own stagger: it asks whether the enabled seat in the row behind is the one naturally nearest,
or one seat further along. Without that normalisation a staggered auditorium reads as a checkerboard
even when it is plainly in columns. Every distinct result was rendered and checked by eye.

- **columns** — the enabled seat behind you is directly behind you; students sit one in front of another
- **checkerboard** — the enabled seat behind you is offset by one seat, so enabled seats run on diagonals
- **row bands** — whole rows enabled, whole rows empty

### The headline: almost everything is columns

| Front-to-back relation | Room/layout pairs |
| --- | --- |
| **columns** | 225 |
| **checkerboard** (true diagonals) | 7 |
| **mixed** — checkerboard in the side blocks, columns in the centre | 6 |
| **row bands** | 3 |
| whole room / empty | 16 |

Broken down by the shape across a row:

| Pattern | Pairs | Typical density | What it is |
| --- | --- | --- | --- |
| every other seat · columns | 135 | 50% | the standard half-capacity plan |
| two seats on, one off · columns | 60 | ~70% | this is what `2/3 Seating` is, in 56 of its 63 tabs |
| every other seat · columns · every 3rd row empty | 15 | ~33% | the `*_ALT3` family outside Wheeler |
| every other seat · mixed checkerboard/columns · every 3rd row empty | 6 | 34% | `Alt3` in Wheeler 150 only |
| every other seat · checkerboard | 5 | ~50% | the genuine diagonals |
| every third seat · columns | 2 | 33% | RSF Field House, one student per table |
| whole rows used · row bands | 3 | varies | `AlternateSeating_61CFA23Final`, `AlternateSeating1` on PMTL 1 |

### The naming is not just inconsistent — it is wrong

> ⚠️ The `DIRECTIONS` tab states: *"alternateseating2 if present is a 'checkerboard' style layout."*
> **Not one tab carrying `AlternateSeating2` produces a checkerboard.** Of the 21 tabs that have the
> column, 19 have seat data: every-other-seat columns on 10 of them, every-third-seat columns on the
> two RSF Field House tabs, empty on 5, the whole room on `ONLINE 100`, and solid runs on `STAN 105`.
> The remaining two are the blank `SAMPLE 100` template sheets.

The seven layouts that really are checkerboards are elsewhere entirely:

| Room | Column | Seats | Pattern |
| --- | --- | --- | --- |
| `SODA 271`, `SODA 273`, `SODA 275`, `SODA 330` | `Alt2` | ~50% | every other seat, checkerboard |
| `WEILL 101` | `AlternateSeating1` | 45 of 87 | every other seat, checkerboard |
| `SODA 277` | `Alt2` | 15 of 30 | checkerboard, one seat at a time, never two adjacent |
| `MULF 159 61BC` | `AlternateSeating3_61CFA25MT` | 46 of 142 | checkerboard, 4 of 11 rows empty |

And the six **mixed** cases are all Wheeler 150 — `Alt3`, `AlternateSeating3_61CFA24MT` and
`CS61C_SP26_ALT3` on `WHLR 150 CS61C` and `WHLR 150 61BC`. In those, the left and right blocks are
checkerboards while the centre block is columns. That is not a mistake in the data; Wheeler's centre
block staggers its rows by half a seat and the side blocks do not, so the same rule produces two
different geometries. It does mean the layout cannot be described in one word.

### What `2/3 Seating` actually does

Two seats enabled, one empty, repeating — in columns. That holds on 58 of the 63 tabs that carry it
(56 cleanly, plus `LEWIS 100` and `WURS 102` which also skip a row). The exceptions:
**`PHYSICS 2` and `PHYSICS 3` use every other seat instead** — the half-capacity plan under a
two-thirds name, which will seat a third fewer students than staff expect. Three more —
`BECHTEL 210`, `HMMB 390`, `PLACEHOLDER 101` — have the column but it selects nothing.

So the rename proposed in [Layout and attribute names](#layout-and-attribute-names) holds up against
the geometry, with one correction: **`alt-seating-diagonal` is the wrong target name for
`AlternateSeating2`**, because that column is not diagonal anywhere. Name by what the column does:

| New name | Shape | Absorbs |
| --- | --- | --- |
| `alt-seating-columns` | every other seat, columns | `AlternateSeating`, `AlternateSeating1`, `AlternateSeating2` on most tabs, `Alt2` on Wheeler |
| `alt-seating-two-thirds` | two on, one off, columns | `2/3 Seating`, `TwoThirds` |
| `alt-seating-columns-skip-rows` | every other seat, every 3rd row empty | the `*_ALT3` family outside Wheeler |
| `alt-seating-diagonal` | true checkerboard | `Alt2` on the Soda rooms, `AlternateSeating1` on `WEILL 101` |
| `alt-seating-one-per-table` | every third seat | `AlternateSeating2` on the two RSF Field House tabs |

Per-room detail for all 257 pairs is on the `Layout patterns` sheet of
[the standardised workbook](#downloads).

### Every column used on fewer than 20 tabs

111 of the 123 column names in the two workbooks appear on fewer than 20 tabs. Only twelve are on 20
or more: `lefty`, `righty`, `aisle`, `front`, `back`, `broken` (105 each), `reserved` (104),
`table` (100), `2/3 seating` (63), `alternateseating` (53), `alternateseating1` (51) and
`alternateseating2` (21).

The rest, with the rooms they appear on — room names are the standardised ones:

| Column | Kind | Tabs | Appears on |
| --- | --- | --- | --- |
| `Alt2` | layout | 7 | SODA 271, SODA 273, SODA 275, SODA 277, SODA 330, WHLR 150 61BC, WHLR 150 CS61C |
| `AlternateSeating61C` | layout | 7 | ANTHRO 160 61BC, BIRGE 50, EVANS 10 61BC, PMTL 1 61BC, SOCS 170 61BC, SODA 405, WHLR 204 61BC |
| `AlternateSeating2_61CFA25MT` | layout | 6 | EVANS 10 61BC, GPBB 100 61BC, LATI 120 61BC, MULF 159 61BC, VLSB 2040 61BC, VLSB 2050 61BC |
| `AlternateSeating3_61CFA25MT` | layout | 6 | EVANS 10 61BC, GPBB 100 61BC, LATI 120 61BC, MULF 159 61BC, VLSB 2040 61BC, VLSB 2050 61BC |
| `WalkingRow` | **attribute** | 6 | RSF FH, RSF FH 61BC, WHLR 150 61A, WHLR 150 61A MT2, WHLR 150 D100, WHLR 150 DO NOT USE |
| `Alt3` | layout | 5 | LKS 245 61BC, PMTL 1 61BC, VLSB 2050 61BC, WHLR 150 61BC, WHLR 150 CS61C |
| `AlternateSeating2_61CFA24MT` | layout | 5 | DWIN 145 61BC, HFAX A1 61BC, PMTL 1 61BC, WHLR 150 61BC, WHLR 150 CS61C |
| `Row ID` | layout (helper) | 5 | SODA 271, SODA 273, SODA 275, SODA 277, SODA 330 |
| `150Wheeler` | layout (whole room) | 4 | WHLR 150 61A, WHLR 150 61A MT2, WHLR 150 D100, WHLR 150 DO NOT USE |
| `2060VLSB` | layout (whole room) | 4 | VLSB 2060, VLSB 2060 61BC, VLSB 2060 D8, VLSB 2060 D8 61BC |
| `47C` | layout | 4 | VLSB 2040 61BC, VLSB 2060 61BC, WHLR 150 61BC, WHLR 150 CS61C |
| `AlternateSeating2_61CSP24MT` | layout | 4 | HFAX A1 61BC, VLSB 2040 61BC, VLSB 2050 61BC, VLSB 2060 61BC |
| `AlternateSeating3_61CSU24Final` | layout | 4 | EVANS 10 61BC, HMMB 390 61BC, LATI 120 61BC, LEWIS 100 61BC |
| `AlternateSeating_61CFA23Final` | layout | 4 | DAVIS 534 61BC, MCCONE 141 61BC, PMTL 1 61BC, TAN 180 61BC |
| `Incomplete` | layout | 4 | HFAX A1 61BC, LEWIS 100 61BC, WHLR 150 61BC, WHLR 150 CS61C |
| `1Pimentel` | layout (whole room) | 3 | PMTL 1, PMTL 1 D8, PMTL 1 D8 61BC |
| `AlternateSeating2_61CSP24FINAL` | layout | 3 | ANTHRO 160 61BC, CORY 277, STAN 106 |
| `AlternateSeating3_61CFA24MT` | layout | 3 | DWIN 145 61BC, WHLR 150 61BC, WHLR 150 CS61C |
| `Anthro160` | layout (whole room) | 3 | AAAPB 160, AAAPB 160 61A, ANTHRO 160 |
| `CS61C_SP26_MT` | layout | 3 | ANTHRO 160 61BC, WHLR 150 61BC, WHLR 150 CS61C |
| `CS61CFinalAltSeating` | layout | 3 | HFAX A1 61BC, LKS 245 61BC, VLSB 2050 61BC |
| `Raw Row` | layout (helper) | 3 | CORY 277, WHLR 150 61BC, WHLR 150 CS61C |
| `RSF` | layout (whole room) | 3 | RSF, RSF 61A, RSF 61BC |
| `VLSB` | layout (whole room) | 3 | VLSB 2040 61BC, VLSB 2050 61BC, VLSB 2060 61BC |
| `Center` | **attribute** | 2 | PMTL 1, PMTL 1 61BC |
| `Broken_OLD` / `Broken_old` | layout (stale) | 2 | DWIN 145 61BC, DWIN 155 61BC |
| `AlternateSeating2_61CFA23MT` | layout | 2 | DWIN 155 61BC, PMTL 1 61BC |
| `AlternateSeating3_61CSU24MT` | layout | 2 | DWIN 155 FILLED, PMTL 1 61BC |
| `CS61C_ALT2` | layout | 2 | PMTL 1 61BC, VLSB 2040 61BC |
| `CS61C_SP25_ALT3` | layout | 2 | DWIN 155 61BC, VLSB 2040 61BC |
| `CS61C_SP26_ALT3`, `CS61C_SU25_ALT2` | layout | 2 each | WHLR 150 61BC, WHLR 150 CS61C |
| `100Sample`, `101MOFF`, `102MOFF`, `105NorthGate`, `10Evans`, `145Dwinelle`, `170SOCS`, `180TAN`, `1LeConte`, `204WHLR`, `20SOCS`, `HGYM220`, `RSFFH`, `WHLR 150` | layout (whole room) | 2 each | the two copies of that room, one per workbook |
| `Undesirable` | layout | 2 | CORY 277, DWIN 155 61BC |
| `Undesireable` *(typo of the above)* | layout | 1 | DWIN 145 61BC |
| `TwoThirds` | layout | 1 | RSF FH 61BC |
| `AlternateSeating3_61CSU23MT`, `AlternateSeatingCS61CSU25MT`, `AlternateSeating_61CSPFinal` | layout | 1 each | PMTL 1 61BC, LKS 245 61BC, VLSB 2060 61BC |

The remaining single-tab entries are all whole-room columns named after their own room
(`100GPBB`, `120Latimer`, `141MCCN`, `155Dwinelle`, `159Mulford`, `2040VLSB`, `2050VLSB`, `222WHLR`,
`237HGYM`, `245LKS`, and so on) — one per room, already renamed to match their tab in the
standardised workbook. The complete list, including those, is on the **`Column index`** sheet, which
carries every column name, its kind, its tab count and the full list of tabs.

## Downloads

| File | What it is |
| --- | --- |
| [Exam_Rooms_Master_standard_labels.xlsx](https://raw.githubusercontent.com/wiki/berkeley-cdss/seating/files/Exam_Rooms_Master_standard_labels.xlsx) | all 77 rooms from both masters under one naming rule, with `Crosswalk`, `Room label standard` and `Layout columns` sheets |
| [WHLR_150_layouts.xlsx](https://raw.githubusercontent.com/wiki/berkeley-cdss/seating/files/WHLR_150_layouts.xlsx) | 13-sheet workbook: `README`, `Summary`, `Capacity vs 744`, `Mode summary`, `Seat comparison` (739 rows aligned across all six definitions), `Mode membership`, `Image parse`, plus verbatim copies of all six Wheeler tabs |
| [whlr150_seat_numbering.png](images/whlr150_seat_numbering.png) | all six definitions with the first and last seat number of every block |
| [whlr150_layouts_overview.png](images/whlr150_layouts_overview.png) | the five 2026-master tabs side by side |
| [whlr150_layouts_gallery.png](images/whlr150_layouts_gallery.png) | every distinct seating pattern the definitions offer |
| [whlr150_disagreements.png](images/whlr150_disagreements.png) | where the six definitions disagree about the same seat |
| [whlr150_floorplan_parse.png](images/whlr150_floorplan_parse.png) | the parse overlaid on the official plan |
| [whlr150_floorplan_vs_sheet.png](images/whlr150_floorplan_vs_sheet.png) | measured arcs vs spreadsheet counts |
| [whlr150_official_floorplan.jpeg](images/whlr150_official_floorplan.jpeg) | the official plan this was checked against |

The verbatim tab copies in the workbook round-trip cell-for-cell against the master sheet, zero-width
characters included, so they can be re-imported as rooms.

## Housekeeping for whoever maintains the master sheet

- The `DIRECTIONS` tab says that as of **2026-04-01** layouts should be renamed
  `alt-seating-columns` / `alt-seating-diagonal`. **None of the six Wheeler definitions have been
  migrated** — and neither has any other room in either workbook.
- `Editing Index` records "150 Wheeler" as last edited **2022-09-11**.
- `61A`'s `AlternateSeating1` duplicates its `AlternateSeating` exactly and could be dropped.
- The CS61BC master holds a second copy of the 61C Wheeler map that has already drifted from the one
  in the 2026 master by one cell (seat A107's `Table`). It also holds its own copies of **31 other
  rooms whose content differs** from the 2026 master's (2 more are identical), plus **14 rooms the
  2026 master does not have at all** — Soda 271/273/275/277/330/405, Etch 3107/3109, Stanley 106,
  Cory 277, Birge 50 among them. See the `Crosswalk` sheet for what each one adds.
- `ANTHRO 160` and `AAAPB 160` both carry a whole-room column called `Anthro160` but list different
  seats (141 rows vs 138). Somebody should confirm whether these are one room or two.
- `61AAAPB160` in the 2026 master and `AAAPB160` in the CS61BC master are byte-identical.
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
- Seat positions are compared across definitions by sheet order, which is valid because all six share
  the same 739-row ordering (verified by identical per-row-letter counts).
- The floor plan parse: binarise → strip line-work by local ink density → grid-search the centre of
  curvature → polar resample → detect row bands radially → measure per-block arc length → fit one
  global seat pitch. Wheelchair symbols were located by rotation-invariant normalised
  cross-correlation and confirmed by eye; table blocks by connected components of solid dark ink.
- Seating blocks are found from the two widest gaps in each definition's set of `x` values, which is
  what makes the first/last seat numbers per block comparable across definitions that use different
  aisle widths.
- Edit dates come from each workbook's `Editing Index` tab and from cell comments. Both files are
  Google Sheets exports and carry no document-level modification metadata, so the export timestamp
  says nothing about when the content was last touched.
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
the 744 / 739 / 730 reconciliation — everything above from *The six room definitions* through
*Capacity: 744, 739 and 730*.

**2 — follow-up**

> Parse the seat layout from the uploaded image.jpeg how do these differ?

Produced the floor-plan parse and the row-by-row comparison against the spreadsheet — the
*Checking against the official floor plan* section.

**3 — follow-up**

> Can you please make a github wiki page with this analysis and upload screenshoots / artifacts
> exported. include my chats.

This page.

**4 — follow-up**

> Here's a 61ABC layout map (uploaded) How does this compare to the other seat maps?
>
> Can you render the seating layouts with the first/last seat number in each section shown.
>
> This was last edited this year. Can you please give a recommendation for which to use. Ignore the
> ZWJ differences in seat names, this is a hack for better presentation in the seating tool we should
> fix separately.
>
> Update the GitHub wiki page when you are done.
>
> Also upload a "new" excel file which standardized the room labels for all rooms.

*Attachment: `CS61BC_Exam_Rooms_Master.xlsx`.*

Added the sixth definition throughout, the
[seat numbering comparison](#seat-numbering-side-by-side), the
[recommendation](#recommendation), and
[room label standardisation](#room-label-standardisation).

---

*Compiled by Claude Opus 5 for @cycomachead. Source data: `2026_Exam_Rooms_Master.xlsx`,
`CS61BC_Exam_Rooms_Master.xlsx` and the official Wheeler Hall Auditorium floor plan.*
