# Yo San course planner

An interactive map of the Fall 2026 MAcCHM / DAcCHM course prerequisites, built to answer three questions a printed schedule can't:

- What can I actually register for right now?
- Which courses unblock the most of what's left?
- How far am I from each benchmark exam?

No install, no account, no build step. Open the link in a browser.

## Getting started

Visit the address it's published at. That's all — there's nothing to download.

**It can't be run by double-clicking a downloaded copy.** The page reads its data from the `data/` folder next to it, and browsers block a `file://` page from reading local files. Opening a downloaded `index.html` shows a short "course data didn't load" page instead of the app. It has to be served over http.

**It needs internet on first load.** The graph library (Cytoscape.js) loads from a CDN. Offline, you'll get an empty canvas.

### If you used a downloaded copy before

Progress is stored per web address, so it does not follow you from a local file to the hosted version. Nothing is lost, but it is stranded until you move it across, once:

1. Open your old local copy and click **Back up to file**.
2. Open the hosted version and click **Restore from file**.

After that the hosted copy is the one that matters.

## Deploying it

Upload `index.html`, `validate.html` and the `data/` folder to any web server. There is no build step and nothing to compile.

To publish a new term, replace the class file in `data/` and point `data/terms.json` at it. Nothing else changes, and no one has to download anything again. Run `validate.html` first — see [Checking the data](#checking-the-data).

## Using it

### Mark what you've finished

Three equivalent ways:

- **✓** on any row in **Ready to take now**.
- **Alt-click** a node in the graph — Option on a Mac.
- Click a course, then **Mark completed** in the right panel.

Everything else recalculates from there. Completed courses collect in **Already done**, the first list in the left panel, with a running count and total units. **↺** on any row puts one back — which is also how you un-mark something you finished long ago, without hunting for its node in the graph.

Two things aren't courses and get their own checkboxes on the left: the 150 hours of clinical theater and observation, and CPR / first aid / CNT certification. Both are required for CL600. The 4 units of qi cultivation compute themselves from whichever QC and tai chi courses you've marked off.

### Pick a goal

Four options in the top left. Each filters the graph down to just what that goal requires, lists those courses in the right panel, and shows a progress bar.

| Goal | Requires | Units |
|---|---|---|
| Whole program | 95 entries — 88 courses and 7 series | 209 |
| First Comprehensive (EX100) | 14 | 38 |
| Pre-clinical exams (EX210 / EX220) | 31 | 82 |
| Graduation Exam (EX300) | 38 | 114 |

Benchmark exams carry no units. The 1 and 2 printed beside them on the schedule are the two sittings offered each term, not credit.

A series counts as one entry carrying all its units, so CL600 is one line worth 10 rather than five lines worth 2. That is where the Graduation Exam's figure comes from: the three internship levels alone are 26 of its 116 units.

The goal changes the advice, not just the view. From a standing start, WM151 outranks CM111 for the First Comprehensive but ties with it for the Graduation Exam — different exams weight the tracks differently.

**One caveat on the Graduation Exam figure.** WM431 accepts *either* internship Level 2 or Level 3, but the count includes both, so 8 of those 116 units are for a course you won't necessarily take. The tool has always counted "one of" options this way; the series work just made the overcount bigger and more visible.

### Read the ready list

**Ready to take now** shows every course whose prerequisites you've satisfied, best first. **The warmer a row, the more of what's left depends on that course** — take the warm ones early and more opens up. A plain white row means nothing else is waiting on it, so take it whenever it fits.

The shading is relative to the strongest course currently listed, not to some fixed scale, so it re-reads itself as you complete things and as you switch goals. Hover a row for the exact count: how many *remaining* courses toward your selected goal depend on it, counted transitively.

This used to be a number in a coloured bubble on each row. The number meant little without explanation, and the bubble cost more width than the title could spare.

Each row carries two buttons: **✓** marks the course done, **+** adds it to your plan and becomes **−** to take it back out. Marking a course done drops it off this list and usually pushes new rows on, since finishing something is what unlocks the next thing.

**Courses that don't run this term are still listed**, because not being offered now says nothing about whether you've already taken it. Their **+** is greyed out — you can't plan them for this term — but **✓** works normally. This is how you record something like WM160 General Psychology, which isn't on the Spring 2027 schedule but is a prerequisite for WM340: tick it off and WM340 can open up.

A **series** — a course taken several times, like the five-part CL600 internship — shows a **›** instead. Open it to see the parts and pick one; see [Series](#series).

### Build a plan

Click `+` on any ready course to add it to **My plan**. The detail panel also has an **Add to plan** button, which is how you add something you're taking with an override or alongside its prerequisite.

Each plan row reads like the other lists: code, course name and units on the first line. The meeting time sits on the line beneath, or the section chooser where there's a choice to make. Click the code or name for the course's detail.

The plan shows a week grid and points out where two courses share a time slot. It's section-aware: CM112 and AC301 both meet Monday at 9, but AC301 has a noon opening, so the grid quietly uses that one and says nothing.

### When two courses share a slot

Nothing is ever blocked. The tool says what's shared and leaves the decision to you, because it often can't know whether there's a real problem — many courses run for part of the term only, and those dates are printed as prose the tool doesn't interpret.

So it says as much as it honestly can, and no more:

- **Both run the full term** — *"CM112 and AC301 both meet M 9a-12p. Both run the full term, so they really do collide."*
- **One runs part of the term** — *"HM320 runs wks 3-12, inside CM112's full term, so they collide for those weeks."* Still certain: a partial range sits inside a full one.
- **Both run part of the term** — *"HM101 runs wks 8-15 and CL611 runs wks 1-8 — worth checking whether those weeks actually meet."* This is the only uncertain case, and the only one that asks you to check.

That last case is not rare. Of the 128 pairs in Fall 2026 that share a slot, 65 involve at least one course with a printed date range.

The banner is amber rather than red, and the affected blocks in the grid are outlined amber too. It's a caution, not an error — your plan is saved either way.

### Resizing the panels

Both side panels have a divider you can drag. Long course titles are the reason: at the default widths a name like *Herbal Patents & Ext. Medicines* runs out of room and is cut off with an ellipsis, and previously the only way to read it was to click through to the graph.

Drag either divider to give a panel as much width as you want; the graph takes what's left, down to a floor of 220px, and no panel goes below 190px. Double-click a divider to put that side back to its default.

Your widths are remembered per browser, under their own storage key — they're a screen preference, not progress, so they never appear in a backup file and restoring a backup won't change them.

Narrowing the window squeezes the panels to fit, but doesn't forget what you chose: widen it again and they come back. Below 900px the panels stack and the dividers disappear.

**You may not need to resize at all.** Any name too long for its column now carries a tooltip with the full text, so hovering reveals it. That's computed per render from what's actually cut off, so it only appears where it's needed.

### Choosing a section

Where a course has more than one opening, the plan row carries a dropdown listing them by time and instructor — *M 3p-6p · Deng* or *Th 9a-12p · Garcia*. Where the schedule prints a part-term range, that appears too, which is how two sections sharing a time are told apart: CL811 runs *wks 1-6* and *wks 7-11*, both Monday at noon. You can also pick straight from the course detail, where each section shows its own **+**.

Until you choose, the row says **Any section** and the solver keeps finding a combination that fits. Once you choose, that section is fixed and everything else works around it. This matters: if you pin AC301 to its Monday 9a section while CM112 is planned, the tool reports the conflict rather than quietly moving you to the noon section. Picking the section you're actually enrolled in is what makes the grid true.

Clicking the section you already hold releases the choice without dropping the course.

Courses with arranged times (internships, observation, herb labs, exams) sit in the list but not the grid, and never count as conflicts.

Blocks in the grid are clickable — click one for that course's detail in the right panel, the same as clicking its node or its row in the course list. Useful when a conflict is flagged and you want to see what each side of it actually needs.

An amber ▲ next to a planned course means its prerequisites aren't marked complete. Not a block — concurrent enrolment is often legitimate here — just worth a second look.

### Save your plan, and get suggestions

**Save plan & see suggestions**, under **My plan**, opens one card with two halves.

**Your plan, on top.** This is the half that prints:

- **Header:** the term, total units and load (full-time, part-time), the date, and the schedule it's based on.
- **Course table:** each course with its section, time, part-term dates, instructor and mode (online or in person), plus the total.
  - A course you haven't picked a section for shows the one the week grid is using, marked *not yet chosen*.
  - A course whose prerequisites aren't marked complete is flagged *check prereqs*.
- **Week grid:** at full size, each block labelled with its time. Courses with arranged times (internships, herb labs) are listed beneath it.
- **Worth checking:** any time clashes, worded as in the plan panel, and any courses still short of prerequisites.
- **Registration:** the term's registration dates.

Click **Print or save as PDF** and choose **Save as PDF** as the printer to keep it as a file. Only your plan prints, in colour; the suggestions stay on screen. The file is named after it, for example *Spring 2027 plan.pdf*. Nothing is uploaded, and nothing needs installing.

This is a copy, not a backup. It can't be restored. To move your progress between browsers, use **Back up to file** (see [Saving your progress](#saving-your-progress)).

**Suggestions, underneath.** These are courses to fill the rest of the term, up to a unit target you pick there (12 to 20; 16 by default). They're based on what you've marked complete and the goal you've chosen.

- Each row shows the course's section, time, instructor, online mark and why it's suggested.
- **+** puts that course into your plan, on the section shown. The row turns green and reads *✓ Added*, and your plan above updates straight away.
- **↺** (revert) takes it back out.

The list is worked out when the card opens, or when you change the target or click **refresh**. It then holds still, so adding one course doesn't reshuffle the rest. Every course in it fits alongside your plan and the others in the list.

How it picks:

- **It starts from your plan.** Anything already in **My plan** stays, including the sections you've chosen, and suggestions are built around it.
- **It reads the ready list in its own order.** Courses that unlock the most of what's left toward your goal come first. A course has to run this term, and at least one of its sections has to fit alongside everything already picked.
- **Corequisites are kept together.** HM111 comes only with HM110 (or after it), CL611 only alongside a CL600 part.
- **It takes one part of a series per term.** For example, the next CL600 internship part you haven't done.
- **It stops at the unit target.** With a narrower goal than **Whole program**, spare units go to the most useful courses beyond the goal, marked *beyond goal*.

Below the list it also shows:

- what else you're ready for, and why it was left out (over the unit target, every section clashes, or its corequisite isn't in the set)
- what you're ready for that doesn't run this term
- what finishing the suggested set would open up next

It errs on the safe side: courses that run for part of the term are still treated as clashing with anything at the same hour. It never changes your progress, and it only changes your plan when you click **+** or **↺**.

### Graph or week

The top of the middle area has a switch: **Prerequisite graph** | **My week**.

- **Prerequisite graph** is the map of every course and what it needs, described under [Trace a chain](#trace-a-chain) below.
- **My week** sets the graph aside and fills the middle with your plan on a full-size week. Use it when you're picking times rather than tracing prerequisites. Each block shows the course, its time, title and instructor, plus the laptop if it's online. Click a block for the course's detail on the right.
  - The clash banner from **My plan** sits above the grid.
  - Courses with arranged times are listed beneath it.
  - The week updates as soon as you add or remove a course anywhere.

The choice is remembered in this browser, like the panel widths, and never goes into a backup file. On a phone the switch isn't shown. The plan panel already has a week there, and the graph has its own show/hide button (see [On a phone](#on-a-phone)).

### Trace a chain

Click any node. The graph dims to that course's lineage: prerequisites behind it in green, what it unlocks ahead in amber. The view zooms in far enough to stay readable, so long chains run off-screen — drag to follow, or click empty space to zoom back out.

The right panel lists **Needs** and **Unlocks** with ✓ / ○ against each, code and course name side by side.
Both are clickable, which is usually a faster way to walk a long chain than tracing it visually. Under Needs, a row
with no qualifier is a plain hard prerequisite; the exceptions say `concurrent ok` or `one of`, and a "one of" row
names every course in the group, so it isn't clickable.

### Series

Some courses are taken more than once, each enrolment a separate course with its own units, its own meeting time and its own instructor. CL600 Practice Internship Level 1 is five of them; the programme requires all five. The others are CL310 (two), CL400 (three), CL700 and CL800 (four each), and the two qi sequences.

On the graph a series is **one node**, labelled with its shape — `5 × 2 units` — rather than five nodes cluttering the clinical corner. Its parts have no nodes of their own.

Open it for the parts. Each lists its own sections, instructor and mode, and carries its own **✓** and **+**, so you tick off and plan the specific one you're taking. The series itself has neither button: it can't be finished in a single click.

**Anything requiring a series waits for every part.** CL700 does not open after one CL600 — it opens after the fifth. **Already done** reflects that with a running count, `CL600 · 3 of 5`, and **↺** there clears the whole series at once.

Which courses form a series is written into the data, not guessed from the course code — see [Maintaining it for a future term](#maintaining-it-for-a-future-term).

### Online or in person

A small **laptop** beside a course means it's delivered via Zoom, the same symbol the printed schedule uses. In person is the default, so it carries no mark.

Delivery mode belongs to a section, not a course, and some courses have one of each. HM110 meets in person on Monday and online on Friday. A course like that gets a **faded** laptop, and hovering it says which sections are online.

Where the tool knows which section you mean, the mark follows that section. That covers each row under **Sections** in the course detail, each block in the week grid, an instructor's section list, and a plan row once you've chosen a section. Everywhere else it describes the course as a whole: the ready list, the course list, the detail heading, and the parts of a series.

The mark isn't drawn on the graph itself, where it would crowd the labels.

### Browse or search the course list

The right panel has two layers. By default it lists every course the selected goal requires, sorted by code, with a status mark against each: green ✓ done, green ○ ready to take, grey ○ still blocked. Change the goal and the list changes with it. Click any row for that course's detail — the same panel you get by clicking its node — and **← All courses** goes back.

Searching filters that list. Type a partial code, a word from a title, or a track name and you get everything close to it; when only one course matches, it opens that course's detail directly instead of making you click a list of one.

Search is scoped to the selected goal, because a course outside the goal has no node on the graph to select. If something you expect is missing, switch to **Whole program**.

### Find an instructor

**Find an instructor**, under the course search, lists everyone teaching this term. Click the box and the full list opens, sorted by last name, with how many courses each person teaches. Type part of a last name to narrow it:

- *De* finds DeStefano and Deng.
- *Li* finds M. D. Li and Lin.
- *Mal* finds Plymale-Mallory: each part of a hyphenated name counts.
- Capitals don't matter.

Use ↑ / ↓ and Enter, or click a name.

Picking someone lists every section they teach, in course order, with its time. Hover a row for its mode and part-term dates.

- **Click a course** to open its detail. An internship part opens its series.
- **+** adds that exact section to **My plan**, and **✓** means it's already there. Click ✓ to take the course back out. These buttons stay in step with the plan, however you change it.

The list is built from the term's class file, so a new term brings its own instructors with no code change. A section taught by two people, such as *Parker / Namin*, appears under each of them, marked *with* the other. *Team* and *TBD* are not names, so they are left out. Clearing the box clears the instructor shown.

#### Filter by day

Under the box is a chip for each weekday that has classes this term. Saturday appears only when something meets on Saturday. Click one or more; choosing several days means any of them, so **Tu** + **Th** reads "on Tuesday or Thursday". **any day** clears them. The days combine with the name:

| You choose | You get |
|---|---|
| An instructor | Every section they teach, in course order. |
| An instructor and days | Only their sections on those days, in timetable order. If they teach none then, it says so and how many they teach on other days. |
| Days only | Every section that meets on those days, in timetable order, each with its instructor. Click a name to narrow to that person. |

The dropdown follows the days too. It lists only people teaching on the chosen days, with counts for those days, such as *Deng · 2 courses on Tu, Th*.

Sections with an arranged time, such as internships and herb labs, meet on no particular day, so any day filter leaves them out.

### On a phone

On a narrow screen (under 900px wide) the panels stack, left panel first, then the right panel, and the page scrolls. Selecting a course scrolls its detail into view for you.

**The graph starts hidden.** On a touch screen it takes over every swipe to pan and zoom, so anyone who scrolled onto it got stuck there, unable to reach the search below. In its place is a **Show prerequisite graph** button.
- Tap it to bring the graph back, framed on whatever course you've selected.
- Tap **Hide prerequisite graph** to put it away again.

The course list, search and detail panel cover everything the graph does, and they're the faster way around on a phone anyway. The header's hint about clicking the graph is hidden at that width too. On a wider screen nothing changes.

## Saving your progress

Two layers, because the automatic one isn't sufficient on its own.

**Automatic.** Everything saves to browser storage on every change. The left panel shows a green dot and the time of the last save. If your browser blocks storage — private browsing, some sandboxed previews — the dot turns amber and says so.

Browser storage is tied to the web address and to that one browser. It doesn't follow you to another device or another browser — and it doesn't carry over from a downloaded copy you may have used before, since that's a different address.

**Backup file.** **Back up to file** downloads a small JSON file. **Restore from file** reads it back. This is what survives switching devices, changing address, or reinstalling a browser.

Back up at the end of each registration period. The automatic layer handles day to day; the file is the only copy that's actually yours.

Restore validates what it reads. Files from another tool or a newer version are rejected with a reason. Course codes that no longer exist are skipped and named, so a backup from an older term restores partially rather than failing outright.

## What the graph means

**Solid arrow** — hard prerequisite.
**Dashed arrow** — corequisite, which the schedule allows concurrently. Doesn't block readiness.
**Ticked node** — marked complete. The bubble takes its track's solid colour and carries a tick
in its top-right corner, so a finished course reads as finished without relying on colour alone.
A series is ticked once enough of its parts are done.
**Ringed node** — every prerequisite satisfied; ready to take.

Alt-click any node — Option on a Mac — to mark it complete or put it back without leaving the graph. A plain click still selects it and traces its chain.

Colours are tracks: TCM theory, herbal medicine, acupuncture, biomedicine, clinical, Taoist studies and qi cultivation, benchmark exams, doctoral.

### Direct and transitive requirements

Every requirement a course has is on the graph, but not every one gets its own arrow. A requirement is **direct** when nothing else that course needs already needs it, and it's drawn. Otherwise it's **transitive** — you reach it by following the arrows through the courses in between — and drawing it again would only repeat what the path already says.

CL600 requires twelve things. The other eleven are all required by the Pre-Clinical Exam, which CL600 also requires, so they arrive through it and only one arrow is drawn, from the exam. Across the whole graph this removes 46 of 194 prerequisite arrows without losing a single relationship.

Nothing is hidden by this. **Needs** in the detail panel lists every requirement, direct or not, and readiness is computed from the full list — so a course never becomes takeable because an arrow wasn't drawn. Corequisites and "one of" groups are never reduced: neither guarantees a specific course was completed, so neither can stand in for one.

## The header

The line across the top names the exact document the figures come from, and links to where the university publishes it:

> Yo San University · Fall 2026 schedule · MAcCHM & DAcCHM · **Version 5** ↗
> 31 Aug – 12 Dec · add/drop through 11 Sept

The version is there so a stale copy is obvious without opening anything, and the link opens the university's course-schedule page, where the current file always is. Beside it are the term's date range and the add/drop deadline — the two dates worth knowing while you plan.

The rest of the calendar — when instruction begins, the add/drop period as the schedule words it, final exams, and the academic holidays — sits in **About this data** with the source detail.

All of it comes from the `calendar` block in the class file, so a new term brings its own dates and its own link with no code change. Like the section date ranges, these strings are copied from the schedule and shown; none of them is parsed, so nothing computes against them.

## What the tool tells you about its own data

The right panel ends with **About this data**, headed by the exact document the figures come from — *Fall 2026 Course Schedule, v5, 2026-08-26* — linking out to the university's course-schedule page, so anyone can check a figure against the source. Under it is every modelling decision and every known disagreement between sources, in plain language: which entries are merged, where the sources contradict each other, and what isn't modelled at all.

The link comes from `source.url` in the class file. Only `http` and `https` addresses become links; anything else is shown as plain text rather than trusted as a destination.

It points at the schedule *page*, not at one version's PDF. The PDF filename carries its version, so a direct link rots the moment a new one is published, while the page always lists the current file. Pinning the revision is the citation's job — `document`, `version` and `dated` name the exact revision the data was transcribed from, so a stale copy shows up in the header without anyone following the link.

A note may carry a status. **Confirmed** means the university has answered; **unconfirmed** means it's our reading and still with them. That distinction is shown to students, so a figure resting on an unconfirmed assumption is visibly different from a settled one:

```json
{ "text": "Benchmark exams are recorded as carrying no units …", "status": "unconfirmed" }
```

These notes live in the data, not in the page. `curriculum.json` carries a `notes` array for things true of the programme, and each class file carries one for things true of that term. Whoever updates the data owns what the tool admits to.

The point is that a student who notices something odd can tell whether it's a bug or a known limit without asking anyone. Resolving the underlying discrepancies is the registrar's business, not this tool's — so the tool states them rather than guessing.

## Where the data comes from

**Current term: Spring 2027.** Course Schedule version 4, dated 8 December 2026, published at [yosan.edu](https://yosan.edu/course-schedule-yo-san-university/). Course numbers, titles, units, meeting times, instructors and delivery modes come from page 1 and the doctoral and exam tables on page 2. Arizona's local classes (Tempe in-person and Arizona-only Zoom sections, timed in MST) are left out, as they were for Fall 2026. Prerequisites follow this schedule's key, on page 2. Compared with the Fall 2026 key it changed CM201 (no longer needs CM100), CM202 (adds CM113), WM212 (needs the anatomy series and WM130, not WM211), WM310 (WM212 completed, not alongside), AC302 (needs the AC201–203 series and CM111–112, not AC301), AC310 (AC301 or AC302) and the Pre-Clinical Exam (adds CM113 and HM210–HM230). Version 4 kept that key; it added second sections of AC220, AC302 and HM310, moved WM151 to Thursday, gave AC310 its meeting times, and set the add/drop deadline (15 January).

**Fall 2026** (`data/classes-2026-fall.json`): Course Schedule version 5, dated 26 August 2026, published at [yosan.edu](https://yosan.edu/course-schedule-yo-san-university/). Course numbers, titles, units, meeting times and instructor come from page 1; the lettered prerequisite key from page 2.

The citation travels with the data, in the `source` block of each class file.

The registration form is a separate document and contains no course listings.

## Known limits

**WM360 Western Pharmacology isn't modelled.** The schedule's key for the Graduation Exam reads "WM360 Western or WM361 Integrative Pharmacology", but WM360 appears nowhere in the university's own curriculum listing, so only WM361 is graphed. A student who took WM360 will be told they're blocked. Worth settling against the catalog.

**Five sections have no instructor.** The two herb labs, which say only "reserve times after registration", and the three benchmark exams. The schedule lists none for them; every other section has one.

**A course still can't be planned section by section.** Sections are listed individually in the detail panel with their own times, and the conflict solver considers each. But the ready list and the graph still show one AC301, and adding it to your plan adds the course, not a chosen section.

**EX210 and EX220 are merged** into one node. Same prerequisites, taken the same term, 2 units combined.

**"At least one CL310 or CL400"** is modelled properly — WM340 and WM420 unlock with either. Same for WM431, which accepts internship Level 2 or Level 3.

**Only direct requirements are drawn.** See [Direct and transitive requirements](#direct-and-transitive-requirements) below. CL600 is the clearest case: the schedule names eleven courses plus the Pre-Clinical Exam, but the exam itself already requires all eleven, so CL600 shows one arrow instead of twelve. The readiness check still tests all of them.

**Prerequisites can only be waived by approved Override Petition.** This tool is a planning aid. Before you register, check the catalog and talk to an academic counselor.

## Maintaining it for a future term

The data is split by how often it changes, and `index.html` holds no course facts of its own.

**`data/curriculum.json`** — what the programme requires. Changes when the curriculum changes, not every term. One entry per course:

```json
"CM201": { "title": "TCM Diagnosis I", "units": 3, "track": "cm", "pre": ["CM111", "CM112"] }
```

`pre` is hard prerequisites, `co` is corequisites the schedule allows concurrently, `anyOf` is groups where any one member counts (`"anyOf": [["CL310", "CL400"]]`), and `flags` names non-course requirements. Omit any of them when empty. Also holds `tracks` (ids and names — the colours are presentation and live in `index.html`), `goals`, and `requirements`.

**Series** are declared in a `series` block, never inferred from the shape of a course code:

```json
"series": {
  "CL600": { "title": "Practice Internship Lv 1", "track": "cl", "required": 5,
             "members": ["CL600A", "CL600B", "CL600C", "CL600D", "CL600E"],
             "pre": ["EX210", "CL100", "…"], "flags": ["hours", "certs", "qi"] }
}
```

Members are ordinary courses carrying `"series": "CL600"`. Prerequisites live on the series and are inherited, and everything else references the series id, never a member.

It has to be declared because no rule over course codes works. CL600A–E carry a trailing letter; the qi sequences don't — they run QC130/QC131 and QC150/QC151/QC152. And a `-1` / `-2` in a term schedule means *another opening of one course*, not a series: AC201-1 and AC201-2 are one course you take once. When transcribing, the curriculum letter and the schedule suffix line up — `A` is `-1`, `B` is `-2` — so the schedule's `CL600-3` is written `CL600C`.

**`data/classes-<term>.json`** — the open classes: what actually runs, and when. This is the file you rewrite each term, and it says nothing about prerequisites. One entry per section, because instructor and delivery mode belong to a section rather than a course:

```json
"AC301": [
  { "section": "1", "meetings": [{ "day": "M", "start": "9a", "end": "12p" }],
    "instructor": "…", "mode": "in-person" },
  { "section": "2", "meetings": [{ "day": "M", "start": "12p", "end": "3p" }],
    "instructor": "…", "mode": "hybrid" }
]
```

`"meetings": []` means an arranged time — the key is required, so you decide rather than forget. A section can list more than one meeting, for a class that runs twice a week. `mode` is `in-person`, `online` or `hybrid`, and is descriptive: scheduling follows whether there are meetings, so an asynchronous class simply has none.

**`data/terms.json`** — points at the current class file. Switching term is this one line, never a code change.

A course in the curriculum with no entry in the class file is understood as not offered this term: it stays on the graph so chains through it stay readable, but it can't be planned and won't appear in the ready list.

Bump `SCHEMA` in `index.html` only if you change the shape of *saved progress*, so old backups are rejected clearly. That's separate from `schemaVersion` in the data files, which guards the data format — bumping one must not invalidate the other.

### What the page does not assume about the data

The data is expected to change a great deal — courses renamed, tracks added, times moved — so the page derives what it can rather than hard-coding it.

- **Text is never treated as markup.** A title, instructor or note containing `&`, `<` or a quote appears exactly as typed. Before this, a course called `Diagnosis <adv>` silently lost the `<adv>` into the DOM.
- **Requirement wording comes from the data.** Rename the 150-hour requirement in `curriculum.json` and the checkbox, the detail panel and the qi note all follow.
- **Unknown tracks still get a colour.** `index.html` holds a palette for the eight current tracks; a track it doesn't recognise gets a colour derived from its key, so a new one is distinguishable rather than another grey.
- **The week grid fits the timetable.** Its window is the earliest start and latest end actually scheduled, never narrower than 8a–9p — an early-morning or late-evening class widens the grid instead of being clipped.
- **A section may meet several times a week**, and a course may have any number of sections.

What stays hard-coded, deliberately: the colours for the eight known tracks, and the standing advice about Override Petitions.

## Checking the data

Open **`validate.html`** after editing anything in `data/`. It reads the same files the explorer reads and reports what it finds, in plain language.

It checks that every course named in a prerequisite, corequisite, any-of group, goal or qi list actually exists; that there are no prerequisite cycles; that units are positive whole numbers and every track resolves; that every section has a unique id, a readable meeting time that ends after it starts, and a recognised mode; and that every class in the term file exists in the curriculum.

It then checks the drawing against the data: that every course running this term has a node, that every relationship is expressed either as its own arrow or as a path through other courses, and that no arrow exists without a relationship behind it.

Errors mean the data is wrong. Warnings mean it's incomplete but usable — that's how the outstanding instructor and mode fields are reported.

The same checks run in CI on every push that touches `data/`, so bad data can't reach the server unnoticed. Both paths use `data/checks.js`, so they can't drift apart.

## Built with

[Cytoscape.js](https://js.cytoscape.org/) with the dagre layout extension, loaded from CDN. No build step, no framework, no dependencies to install. The data is JSON, fetched at load by a module script — which is why the page has to be served over http rather than opened from disk.
