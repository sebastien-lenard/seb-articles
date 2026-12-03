<!-- docs/supp/0020_synthetic_data/0020_synthetic_data_ai_conversation.md -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 Sebastien Lenard <sebastien.lenard@gmail.com> and Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Oil and gas drilling synthetic data - AI conversation
Exported on: 11/29/2026, 8:40:11 PM

Here, I chat with Gemini to create an Excel file containing drill synthetic data for a set of wells in Alberta.

---

**You:**
which formation is still very productive and has a lot of small oil and gas company wells in alberta

**Gemini:**
The **Cardium Formation** and the **Clearwater Formation** are the primary examples in Alberta that combine high ongoing productivity with heavy concentration of small and junior oil and gas operators, alongside the broader **Mannville Group** and **Belly River Formation**.

Alberta Oil and Gas Companies

While giant plays like the Montney and Duvernay produce massive volumes, their deep, high-pressure wells often cost $8M–$12M+ to drill and complete, pricing out most smaller companies. Juniors and small independents thrive in shallower, lower-cost formations with existing pipeline infrastructure:

Belloy Petroleum Consulting LTD.+ 1

*IMAGE*
 Western Canada Sedimentary Basin cross-section. Source: ResearchGate### Top Productive Formations for Small Operators

* **The Cardium Formation (Central / West-Central Alberta):** Historically one of Alberta’s most famous conventional oil plays (anchored by the massive Pembina field), the Cardium remains highly productive today thanks to modern horizontal drilling and multi-stage fracking. Because it is relatively shallow and well-mapped with existing infrastructure, dozens of small and mid-sized producers (such as Bonterra Energy, Yangarra Resources, and InPlay Oil) operate thousands of active wells across areas like Pembina, Willesden Green, and Ferrier.

Alberta Oil and Gas Companies+ 1
* **The Clearwater Formation (North-Central Alberta):** The Clearwater (part of the Lower Mannville) is one of the highest-return heavy oil plays in North America. It is dominated by agile small-to-mid-sized companies (like Headwater Exploration, Tamarack Valley, and Rubellite Energy). Operators use **multi-lateral "fishbone" horizontal wells**—drilling multiple open-hole legs from a single vertical wellbore—which avoids expensive hydraulic fracturing and delivers rapid payouts.
* **The Mannville Group (Eastern & Central Alberta):** Encompassing dozens of stacked sandstone channels (such as the Sparky, Lloydminster, Glauconitic, and Ostracod zones), the Mannville accounts for a massive share of Alberta's total well count. Shallow depths and low drilling costs make it the classic proving ground for small private operators and junior startups producing heavy-to-medium oil and shallow gas.
* **The Belly River Formation (Central Alberta):** Sitting above the Cardium, this shallower sandstone formation produces light oil and liquids-rich gas. Companies like Yangarra Resources and Lotus Creek actively target it because wells are inexpensive to drill and can often tie directly into existing Cardium batteries and pipelines.

Alberta Oil and Gas Companies

| Formation | Primary Resource | Typical Depth | Why Small Operators Favor It |
| --- | --- | --- | --- |
| **Cardium** | Light oil & NGLs | \~1,200 – 2,200 m | Extensive existing pipelines, predictable geology, low risk |
| **Clearwater** | Conventional heavy oil | \~400 – 800 m | No fracking required (multi-lateral open-hole wells), fast capital payback |
| **Mannville Group** | Heavy/medium oil & gas | \~500 – 1,800 m | Low entry costs, stacked pay zones, huge inventory of existing wellbores |
| **Belly River** | Light oil & gas | \~800 – 1,500 m | Shallow drilling depths, shares surface infrastructure with Cardium plays |

---

**You:**
choose a formation most common for small oil and gas company and invent 5 names of wells close together, knowing that wells should be horizontal at some points

**Gemini:**
The **Cardium Formation** (specifically in the Pembina / Willesden Green area of West-Central Alberta) is the classic choice for small and junior operators, as it relies heavily on horizontal drilling and multi-stage fracturing from shared multi-well pads.

In Alberta, oil and gas wells are named using a strict standardized convention regulated by the Alberta Energy Regulator (AER) based on the **Dominion Land Survey (DLS)** grid:
`[Operator Name] [Pad/Surface Location] [Field Name] [Bottom-Hole Legal Subdivision]-[Section]-[Township]-[Range]W5`

When horizontal wells are drilled close together from the same multi-well pad, they share the same **Surface Location** (the pad) and often the same **Township and Range**, while their **Bottom-Hole Coordinates** fan out horizontally into adjacent sections or Legal Subdivisions (LSDs) in parallel rows. The `HZ` (or `02/`, `03/` well event sequence) denotes a horizontal wellbore.

### 5 Invented Horizontal Wells in the Cardium Formation

Using a fictional junior operator (**"Prairie Ridge Energy Ltd."**) drilling a multi-well pad in the **Pembina Cardium** pool (Township 48, Range 8, West of the 5th Meridian):

1. **PRAIRIE RIDGE PEMBINA 102/04-14-048-08W5/00**

* **Surface Pad:** LSD 01-14-048-08W5
* **Trajectory:** Drilled north-to-south, landing horizontally in the Cardium sandstone and terminating in the southwest corner (LSD 04) of Section 14.
2. **PRAIRIE RIDGE PEMBINA 100/03-14-048-08W5/00**

* **Surface Pad:** LSD 01-14-048-08W5 (same pad, \~15 meters east of Well #1)
* **Trajectory:** Parallel horizontal lateral drilled 200 meters east of the first well, terminating in LSD 03 of Section 14.
3. **PRAIRIE RIDGE PEMBINA 100/02-14-048-08W5/00**

* **Surface Pad:** LSD 01-14-048-08W5 (same pad)
* **Trajectory:** Parallel horizontal lateral stepping out another 200 meters east, terminating in LSD 02 of Section 14.
4. **PRAIRIE RIDGE PEMBINA 102/13-11-048-08W5/00**

* **Surface Pad:** LSD 01-14-048-08W5 (same pad, drilled southward across the section line)
* **Trajectory:** Extended-reach horizontal well crossing south into the neighboring section, terminating in the northwest corner (LSD 13) of Section 11.
5. **PRAIRIE RIDGE PEMBINA 100/14-11-048-08W5/00**

* **Surface Pad:** LSD 01-14-048-08W5 (same pad)
* **Trajectory:** Parallel extended-reach lateral running alongside Well #4 into LSD 14 of Section 11.

### How to Read These Well Names

* **100 / 102:** The **Lahee/Event Sequence Code**. `100` means it is the first well drilled in that specific bottom-hole LSD; `102` means a vertical or older legacy well already existed in that LSD, so this horizontal leg is the second well event there (common in mature fields like Pembina).
* **04-14-048-08W5:** The **Bottom-Hole Location** (LSD 04, Section 14, Township 48, Range 8, West of the 5th Meridian)—where the horizontal tip ends, rather than where the surface rig sits.
* **/00:** The **Drilling Event Sequence** (`00` indicates the original horizontal wellbore; `/02` would indicate a re-entry or whipstock sidetrack).

Want me to diagram how these 5 horizontal wells fan out across the DLS grid?Yes

---

**You:**
super. I'm actually building an excel sheet having the drilled measured depth (m) at date/time for each of the 5 wells, each well on a specific tab.   
 I suggest to have the tab named 100\_14-11-048-08W5\_00 for instance. Then first line of the sheet "Well 100/14-11-048-08W5/00" then headers "date time" and "measured depth (m)"   
 then I was imagining having 7 days of measurements, every hour, 24/24.   
 Do you think there is better labels, imagining a small oil and gas drilling contractor for prairie ridge?   
 What'd be an realistic name for such a daily excel file?   
 are measurements more realistic for albertan companies if in feet?   
 how much average progress per hour could we imagine? maybe a well progress is slightly faster than another, and to create the depth series, i can use a randomnizer in excel, with a standard deviation?

**Gemini:**
Your structure is very close to what real drilling engineers and Directional Drilling / MWD (Measurement While Drilling) contractors in Alberta generate. A few industry-standard refinements will make your workbook look genuinely authentic to a Calgary-based operator.

### 1. Units: Meters vs. Feet in Alberta

Stick with **meters (`m`)**. Since Canada metricated in the late 1970s, all regulatory submissions to the **Alberta Energy Regulator (AER)**, geological tops, directional surveys, and Daily Drilling Reports (DDRs) are strictly in **meters** (and Rate of Penetration in **`m/hr`**). While US service companies occasionally have legacy imperial sensors on a rig, the deliverables sent to an operator like Prairie Ridge are always converted to metric.

### 2. Realistic Excel File Name

In the field, a drilling contractor (e.g., *Foothills Directional Drilling* or *Chinook MWD Services*) or a rig's Electronic Drilling Recorder (EDR, such as Pason or Totco) exports time-series logs with the operator, pad location, report type, and date stamp.

* **From a Directional / MWD Contractor:**
`PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx`
* **From a Rig Data System (Pason EDR export):**
`EDR_TimeLog_PrairieRidge_Pembina_01-14-048-08W5_7Day.xlsx`

### 3. Tab Names, Title Rows, and Column Headers

Your proposed tab naming convention (`100_14-11-048-08W5_00`) is spot-on because Excel forbids forward slashes (`/`) in worksheet names. Replacing `/` with `_` or `-` is standard practice.

For the top rows and headers, contractors typically include a tiny metadata block in rows 1–3 before the data table so anyone opening a single tab knows the surface pad and rig, followed by standard EDR/MWD column headers:

* **Row 1:** `Well: PRAIRIE RIDGE PEMBINA 100/14-11-048-08W5/00`
* **Row 2:** `Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium`
* **Row 3:** *(Blank)*
* **Row 4 (Headers):**

* Instead of `"date time"`, use **`Timestamp (MST)`** or **`Date/Time (Local)`** (formatted as `YYYY-MM-DD HH:MM`).
* Instead of `"measured depth (m)"`, use **`Bit Depth (m MD)`** or **`Measured Depth (m MD)`**. Adding `MD` distinguishes it from `TVD` (True Vertical Depth)—crucial in horizontal wells where MD keeps climbing while TVD stays flat at \~1,750 m.
* *(Optional realistic column)*: **`ROP (m/hr)`** (Rate of Penetration—the hourly delta).

### 4. Realistic Drilling Rates (ROP) & Depth Progression

A typical Cardium horizontal well in Pembina reaches a **Total Measured Depth (TMD) of \~3,200 m to 3,800 m** (roughly 1,750 m vertical depth + a 1,500–2,000 m horizontal lateral leg).

Because your dataset covers **7 days (168 hours)**, a single well can realistically be drilled from spud (surface) to Total Depth within that exact window—Cardium wells routinely take **6 to 9 days** to drill. However, drilling speed isn't constant from hour to hour:

| Drilling Phase | Typical Depth Range | Avg. Progress (`m/hr`) | Operational Notes |
| --- | --- | --- | --- |
| **Surface Hole** | 0 – 450 m | **40 – 65 m/hr** | Soft shallow shales/sandstones; fast drilling, followed by a \~12–18 hr pause (`0 m/hr`) to run and cement surface casing. |
| **Intermediate / Vertical** | 450 – 1,500 m | **25 – 40 m/hr** | Steady vertical drilling down toward the kick-off point. |
| **Curve / Build Section** | 1,500 – 1,950 m | **12 – 20 m/hr** | Slows down significantly as the directional driller slides the mud motor to bend the well 90 degrees into the Cardium zone. |
| **Horizontal Lateral** | 1,950 – 3,500 m | **20 – 35 m/hr** | Smooth rotary drilling through the Cardium sandstone, interrupted every \~2–3 hours by brief connection pauses (\~15 mins) to add a 30 m stand of drill pipe. |

### 5. Excel Formula to Simulate Realistic Depth Series

To make each of the 5 wells progress at slightly different speeds—and include natural drilling variability plus occasional flat periods (pipe connections, bit trips, or mud circulation)—avoid a pure uniform random walk, as depth can never go backward.

Assuming **Row 5** is your starting depth (e.g., `0.0` or `450.0` in cell `B5`), put this formula in **`B6`** and drag it down for 168 rows:

```
=B5 + MAX(0, IF(RAND()<0.12, 0, NORM.INV(RAND(), 22, 6)))

```

* **`22` (Mean `m/hr`):** Change this slightly per well tab to give each well a distinct speed (e.g., `19` for a slower well with harder rock, `24` for the fastest well). Over 168 hours with \~12% downtime, a mean of `22 m/hr` puts the well right around **\~3,250 m MD** at the end of Day 7.
* **`6` (Standard Deviation):** Creates natural hour-to-hour fluctuation between \~10 m/hr and \~34 m/hr.
* **`IF(RAND()<0.12, 0, ...)`:** Simulates a realistic 12% chance in any given hour that the rig is circulating mud, surveying, or tripping pipe (0 meters gained, depth stays flat).
* **`MAX(0, ...)`:** Guarantees the bit never moves backward if the normal distribution rolls a negative outlier.

*(Tip: Once you generate the random numbers, copy and **Paste Values** so the depths don't recalculate every time you open the sheet.)*

---

**You:**
so, for well PRAIRIE RIDGE PEMBINA 100/14-11-048-08W5/00, imagining we start 11/19 at 10:00 am. How to make sure that avg progress is different at the 4 distinct drilling phase?

**Gemini:**
To make the drilling progress automatically shift across the 4 phases in Excel, use a nested `IF` (or `IFS`) formula that checks the **previous hour's depth** (e.g., cell `B5`) and swaps the mean ROP, standard deviation, and downtime probability depending on which depth zone the bit is currently in.

Since Well `100/14-11-048-08W5/00` is one of the extended-reach horizontal wells reaching into Section 11, its Total Measured Depth (TMD) will be roughly **3,500 m**—which fits neatly into your 7-day window starting **2026-11-19 10:00** and ending **2026-11-26 10:00** (168 hours).

### 1. Phase Thresholds & Parameters for `100/14-11-048-08W5/00`

| Phase | Depth Window (`m MD`) | Mean ROP (`m/hr`) | Std. Dev (`m/hr`) | Downtime Chance | Operational Realism |
| --- | --- | --- | --- | --- | --- |
| **1. Surface Hole** | `0 – 450 m` | `52` | `8` | `5%` | Fast drilling through shallow glacial till/shales (\~9 hrs total). |
| **2. Vertical / Intermediate** | `450 – 1,500 m` | `32` | `6` | `10%` | Steady rotary drilling down to the Kick-Off Point (\~36 hrs). |
| **3. Curve / Build Section** | `1,500 – 1,950 m` | `16` | `4` | `15%` | Slower directional "sliding" to build angle from 0° to 90° (\~33 hrs). |
| **4. Horizontal Lateral** | `1,950 – 3,550 m` | `26` | `7` | `12%` | Fast lateral drilling through Cardium sand, stopping at TD (\~70 hrs). |

*(Once the well reaches **3,550 m**, the formula caps progress at `0` so the rig stops drilling and simulates circulation/tripping out of the hole for the remaining hours of Day 7.)*

### 2. Step-by-Step Excel Setup

Assuming your table headers are on **Row 4**:

* **Cell `A5`:** Enter `2026-11-19 10:00` (format as `yyyy-mm-dd hh:mm`).
* **Cell `A6`:** Enter `=A5 + TIME(1,0,0)` and drag down to `A173` (168 hours = 7 full days).
* **Cell `B5`:** Enter `0` (spud depth in meters).

#### Formula for Cell `B6` (Drag down to `B173`):

```
=B5 + IF(B5>=3550, 0,
  MAX(0,
    IF(B5<450,   IF(RAND()<0.05, 0, NORM.INV(RAND(), 52, 8)),
    IF(B5<1500,  IF(RAND()<0.10, 0, NORM.INV(RAND(), 32, 6)),
    IF(B5<1950,  IF(RAND()<0.15, 0, NORM.INV(RAND(), 16, 4)),
                 IF(RAND()<0.12, 0, NORM.INV(RAND(), 26, 7))
  )))))

```

*(Note: Excel accepts line breaks inside formulas if pasted directly into the formula bar, making it much easier to read and tweak per tab.)*

### 3. Optional: Realistic Surface Casing Pause (Around 450 m)

In real Alberta drilling, after finishing the Surface Hole (`~450 m`), the rig pauses for **12 to 16 hours** to pull out, run surface casing, and wait on cement (WOC) before drilling ahead.

If you want that classic flat "stair-step" shelf on your depth-vs-time chart without making the formula overly complex:

1. Drag the formula down so the column generates all 168 rows.
2. Copy Column B and **Paste Values** (`Ctrl+Shift+V`) to lock the numbers.
3. Find the row where depth first crosses `450 m` (around **Row 14**, `2026-11-19 19:00`).
4. Set that depth value across the next **12 rows** (representing a 12-hour casing/cementing flatline), and shift the subsequent hourly increments down by 12 rows.

### 4. Differentiating the Other 4 Wells

When copying this tab to the remaining 4 wells on the pad, slightly adjust two numbers in the formula so each well has a realistic operational story:

* **Final TD (`3550`):** Use `3150`–`3300` for the three Section 14 wells (`04-14`, `03-14`, `02-14`) since they don't cross the section line, and `3500`–`3650` for the two extended-reach Section 11 wells (`13-11`, `14-11`).
* **Lateral Mean ROP (`26`):** Vary between `22` (harder/tighter rock or extra mud motor trouble) and `30` (smooth drilling).

---

**You:**
super. so the pause is only at 450 m, not when crossing deeper formations?   
 the formula gives a very precise depth, but maybe we should cut precision? which is more realistic? half a meter? less?   
 you confirm that PrairieRidge\_01-14-048-08W5\_MWD\_DepthTime\_2026-11-24.xlsx filename can have the 5 tabs for each well (is the filename consistent?)?   
 What should i write as row 2 for the 4 other wells?   
 I'm not sure to understand how to adapt the formula for the 4 other wells?

**Gemini:**
Here are the answers to each of your five questions to make the workbook completely consistent and field-accurate:

### 1. Why the Big Pause is Only at \~450 m (Surface Casing)

In modern Cardium horizontal wells in Pembina, operators drill what is called a **"monobore" or two-string well design**:

* **Surface Casing (\~450 m):** Required by the Alberta Energy Regulator (AER) to protect shallow freshwater aquifers. You *must* stop drilling, pull out of the hole, run steel casing, and wait on cement (creating that **12–16 hour flatline**).
* **Deeper Formations (Belly River, Lea Park, Cardium):** Once past 450 m, the rig drills all the way through the vertical, curve, and horizontal sections in **one continuous open-hole run** without setting intermediate casing. The only pauses deeper down are brief **15–30 minute pipe connections** every \~28–30 m (which are already captured by your `10%–15%` random zero-progress hours) or an occasional 6-hour bit trip if a drill bit wears out.

### 2. Realistic Depth Precision (`0.1 m` or `0.5 m`)

Real Electronic Drilling Recorders (like Pason) and MWD logs record depth to **one or two decimal places** (e.g., `1425.4 m` or `1425.45 m`), because drill pipe joints are tallied to the centimeter (`9.45 m` per joint). **Rounding to `0.1 m` (10 cm)** is the cleanest and most realistic choice.

Wrap your `NORM.INV` calculation in `ROUND(..., 1)` so you don't get messy 10-decimal floats like `1425.3849201`:

```
=ROUND(B5 + IF(B5>=3550, 0,
  MAX(0,
    IF(B5<450,   IF(RAND()<0.05, 0, NORM.INV(RAND(), 52, 8)),
    IF(B5<1500,  IF(RAND()<0.10, 0, NORM.INV(RAND(), 32, 6)),
    IF(B5<1950,  IF(RAND()<0.15, 0, NORM.INV(RAND(), 16, 4)),
                 IF(RAND()<0.12, 0, NORM.INV(RAND(), 26, 7))
  ))))), 1)

```

### 3. Filename Consistency for a 5-Tab Pad Workbook

Yes—`PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-26.xlsx` is completely consistent for a single multi-well pad file.

* Because all 5 wells are drilled from the **same surface pad** (`01-14-048-08W5`), contractors group all wells on that pad into one master workbook and use the **bottom-hole location** for each tab name (`102_04-14-048-08W5_00`, `100_03-14-048-08W5_00`, etc.).
* **One tiny tweak on the date in the filename:** Since your data starts `2026-11-19` and runs 7 days through `2026-11-26`, use **`2026-11-26`** (the final/latest date of the log) rather than `2026-11-24`.

### 4. Exact Row 1 & Row 2 Headers for All 5 Tabs

In the field, a single drilling rig "skids" (walks hydraulically 10–15 meters across the gravel pad) from one wellhead to the next, so **Surface Pad, Rig, and Target Formation stay identical** across all 5 tabs—only the Well Name in Row 1 changes:

| Tab Name | Row 1 (`A1`) | Row 2 (`A2`) |
| --- | --- | --- |
| `102_04-14-048-08W5_00` | `Well: PRAIRIE RIDGE PEMBINA 102/04-14-048-08W5/00` | `Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium` |
| `100_03-14-048-08W5_00` | `Well: PRAIRIE RIDGE PEMBINA 100/03-14-048-08W5/00` | `Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium` |
| `100_02-14-048-08W5_00` | `Well: PRAIRIE RIDGE PEMBINA 100/02-14-048-08W5/00` | `Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium` |
| `102_13-11-048-08W5_00` | `Well: PRAIRIE RIDGE PEMBINA 102/13-11-048-08W5/00` | `Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium` |
| `100_14-11-048-08W5_00` | `Well: PRAIRIE RIDGE PEMBINA 100/14-11-048-08W5/00` | `Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium` |

*(Note: If you want the timestamps to be even more realistic across the pad, wells on a multi-well pad are drilled sequentially—one after another—rather than simultaneously by 5 rigs, though having them share the same 7-day template window works fine if your goal is comparing drilling curves side-by-side.)*

### 5. How to Adapt the Formula for the Other 4 Wells

Look at the **two numbers highlighted below** in the formula—those are the only two numbers you need to change from tab to tab:

`=ROUND(B5 + IF(B5>=` **`[TD_DEPTH]`** `, 0, MAX(0, IF(B5<450, IF(RAND()<0.05, 0, NORM.INV(RAND(), 52, 8)), IF(B5<1500, IF(RAND()<0.10, 0, NORM.INV(RAND(), 32, 6)), IF(B5<1950, IF(RAND()<0.15, 0, NORM.INV(RAND(), 16, 4)), IF(RAND()<0.12, 0, NORM.INV(RAND(), ` **`[LATERAL_SPEED]`** `, 7)))))))), 1)`

Why those two numbers?

1. **`[TD_DEPTH]` (Total Depth):** Wells `04-14`, `03-14`, and `02-14` stay inside Section 14, so their horizontal legs are shorter (`~3,150 m` to `3,250 m`). Wells `13-11` and `14-11` cross south into Section 11, so they are longer (`~3,500 m` to `3,600 m`).
2. **`[LATERAL_SPEED]` (Horizontal Mean `m/hr`):** Changing this gives each well a slightly faster or slower horizontal drilling rate.

Use these exact values for each tab:

* **Tab 1 (`102_04-14-048-08W5_00`):** Set `[TD_DEPTH]` = **`3150`**, `[LATERAL_SPEED]` = **`24`** *(Standard Section 14 well, average speed)*
* **Tab 2 (`100_03-14-048-08W5_00`):** Set `[TD_DEPTH]` = **`3200`**, `[LATERAL_SPEED]` = **`29`** *(Fastest well—smooth Cardium sandstone)*
* **Tab 3 (`100_02-14-048-08W5_00`):** Set `[TD_DEPTH]` = **`3250`**, `[LATERAL_SPEED]` = **`21`** *(Slightly slower—tighter rock / extra directional sliding)*
* **Tab 4 (`102_13-11-048-08W5_00`):** Set `[TD_DEPTH]` = **`3600`**, `[LATERAL_SPEED]` = **`27`** *(Longest extended-reach well into Sec 11, brisk pace)*
* **Tab 5 (`100_14-11-048-08W5_00`):** Set `[TD_DEPTH]` = **`3550`**, `[LATERAL_SPEED]` = **`26`** *(Your baseline extended-reach well)*

Want me to generate and deliver this complete 5-tab Excel file for you?Yes

---

**You:**
super.    
 you said that when the drill was down, it was for several hours, maybe the formula doesn't get that right?   
 do you confirm that the wells are drilled sequentially? and we have 5 wells across the same pad, right? so maybe it's more realistic if i have each well starting after the previous well drilled? then the file would be more a historic file until today? do you think it's more realistic?

**Gemini:**
Those two instincts are spot-on—fixing both will elevate your dataset from "good simulation" to indistinguishable from a real Pason EDR or directional contractor export.

### 1. Multi-Hour Downtime Events (Stateful Formula)

You caught a classic statistical quirk: `RAND()<0.12` flips an independent coin every hour, which produces scattered 1-hour blips rather than realistic **multi-hour pauses** (like a 14-hour surface casing cement job or a 6-hour bit trip).

You can make the formula **stateful** by checking whether the previous hour was already paused (`B5=B4`):

* If the rig was **actively drilling** last hour (`B5>B4`), there is a small chance (**`6%`**) of triggering a breakdown, survey, or bit trip.
* If the rig was **already stopped** last hour (`B5=B4`), there is a high chance (**`75%`**) it *stays* stopped this hour—which naturally generates realistic **3-to-8 hour flatlines** instead of isolated 1-hour blips.

#### Upgraded Formula for Cell `B6` (Drag down to `B173`):

```
=ROUND(B5 + IF(B5>=3550, 0,
  IF(IF(B5=B4, RAND()<0.75, RAND()<0.06), 0,
    MAX(0,
      IF(B5<450,   NORM.INV(RAND(), 52, 8),
      IF(B5<1500,  NORM.INV(RAND(), 32, 6),
      IF(B5<1950,  NORM.INV(RAND(), 16, 4),
                   NORM.INV(RAND(), 26, 7)
    )))))), 1)

```

*(Note: For the very first row `B6`, `B5` is `0` and `B4` is the text header `"Measured Depth (m MD)"`, so `B5=B4` evaluates to `FALSE` cleanly without errors!)*

### 2. Sequential Pad Drilling Leading Up to Today (Nov 24, 2026)

Yes—**100% confirmed**. On a 5-well pad (`01-14-048-08W5`), there is only **one drilling rig** (*Precision Rig #142*). Drilling contractors never park 5 rigs on a single gravel pad; instead, the rig drills Well #1 to Total Depth, skids 10–15 meters on hydraulic walking feet over \~12–24 hours, and spuds Well #2.

Building the workbook as a **historical pad campaign concluding today, November 24, 2026**, is vastly more realistic. With 5 wells taking \~6.5 to 7.5 days each (plus \~18–24 hours of rig skid time between wells), the entire 5-well pad campaign spans roughly **38 days**—starting mid-October 2026 and wrapping up right now.

#### Realistic Pad Drilling Schedule (Ending Nov 24, 2026)

All 5 wells share the same surface pad (`01-14-048-08W5`) and are drilled from west to east in sequence:

| Drilling Order | Tab Name | Start Timestamp (`A5`) | End Timestamp (`A173`) | Target TD (`m MD`) | Lateral Speed (`m/hr`) | Pad Operational Story |
| --- | --- | --- | --- | --- | --- | --- |
| **Well 1** | `102_04-14-048-08W5_00` | `2026-10-18 06:00` | `2026-10-25 06:00` | `3150` | `24` | Pad opener; steady benchmark run. |
| *(Rig Skid)* | *\~24 hrs hydraulic walk* | — | — | — | — | *Rig moves 15 m east across pad.* |
| **Well 2** | `100_03-14-048-08W5_00` | `2026-10-26 06:00` | `2026-11-02 06:00` | `3200` | `29` | Fastest well; crew dialed in mud weights. |
| *(Rig Skid)* | *\~18 hrs hydraulic walk* | — | — | — | — | *Rig moves 15 m east across pad.* |
| **Well 3** | `100_02-14-048-08W5_00` | `2026-11-03 00:00` | `2026-11-10 00:00` | `3250` | `21` | Slower lateral; extra motor slide time. |
| *(Rig Skid)* | *\~24 hrs hydraulic walk* | — | — | — | — | *Rig re-orients south toward Sec 11.* |
| **Well 4** | `102_13-11-048-08W5_00` | `2026-11-11 00:00` | `2026-11-18 00:00` | `3600` | `27` | Extended-reach south into Section 11. |
| *(Rig Skid)* | *\~10 hrs hydraulic walk* | — | — | — | — | *Final rig skid on pad.* |
| **Well 5** | `100_14-11-048-08W5_00` | `2026-11-17 10:00` | `2026-11-24 10:00` | `3550` | `26` | Final pad well—just hit TD this morning! |

### 3. Updated Filename for the Completed Pad File

Because the workbook now captures the complete historical depth-time log for all 5 wells up to today's date (`2026-11-24`), your original date stamp actually fits perfectly:

`PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx`

*(Tip: When you put the tabs in Excel, order them left-to-right in drilling order `04-14` → `03-14` → `02-14` → `13-11` → `14-11` so anyone clicking through the tabs follows the rig chronologically across the pad.)*

Want me to generate this exact 5-tab Excel workbook with the sequential dates and multi-hour pauses?Yes

---

**You:**
could you give the updated formulas for the 4 other wells?

**Gemini:**
Here are the exact ready-to-paste formulas for cell **`B6`** on each of the 4 remaining tabs (dragged down to `B173`), paired with their exact start timestamps for cell **`A5`**.

Each formula uses the stateful multi-hour pause logic (`IF(B5=B4, RAND()<0.75, RAND()<0.06)`), `0.1 m` rounding, and the tailored Target TD and Lateral Speed for that specific well.

### Well 1: `102_04-14-048-08W5_00` (Pad Opener)

* **Cell `A5` Start Time:** `2026-10-18 06:00`
* **Parameters:** Target TD = `3150 m` | Lateral Mean Speed = `24 m/hr`
* **Cell `B6` Formula:**

```
=ROUND(B5 + IF(B5>=3150, 0,
  IF(IF(B5=B4, RAND()<0.75, RAND()<0.06), 0,
    MAX(0,
      IF(B5<450,   NORM.INV(RAND(), 52, 8),
      IF(B5<1500,  NORM.INV(RAND(), 32, 6),
      IF(B5<1950,  NORM.INV(RAND(), 16, 4),
                   NORM.INV(RAND(), 24, 7)
    )))))), 1)

```

### Well 2: `100_03-14-048-08W5_00` (Fastest Well)

* **Cell `A5` Start Time:** `2026-10-26 06:00`
* **Parameters:** Target TD = `3200 m` | Lateral Mean Speed = `29 m/hr`
* **Cell `B6` Formula:**

```
=ROUND(B5 + IF(B5>=3200, 0,
  IF(IF(B5=B4, RAND()<0.75, RAND()<0.06), 0,
    MAX(0,
      IF(B5<450,   NORM.INV(RAND(), 52, 8),
      IF(B5<1500,  NORM.INV(RAND(), 32, 6),
      IF(B5<1950,  NORM.INV(RAND(), 16, 4),
                   NORM.INV(RAND(), 29, 7)
    )))))), 1)

```

### Well 3: `100_02-14-048-08W5_00` (Slower Lateral / Extra Sliding)

* **Cell `A5` Start Time:** `2026-11-03 00:00`
* **Parameters:** Target TD = `3250 m` | Lateral Mean Speed = `21 m/hr`
* **Cell `B6` Formula:**

```
=ROUND(B5 + IF(B5>=3250, 0,
  IF(IF(B5=B4, RAND()<0.75, RAND()<0.06), 0,
    MAX(0,
      IF(B5<450,   NORM.INV(RAND(), 52, 8),
      IF(B5<1500,  NORM.INV(RAND(), 32, 6),
      IF(B5<1950,  NORM.INV(RAND(), 16, 4),
                   NORM.INV(RAND(), 21, 7)
    )))))), 1)

```

### Well 4: `102_13-11-048-08W5_00` (Longest Extended-Reach Well)

* **Cell `A5` Start Time:** `2026-11-11 00:00`
* **Parameters:** Target TD = `3600 m` | Lateral Mean Speed = `27 m/hr`
* **Cell `B6` Formula:**

```
=ROUND(B5 + IF(B5>=3600, 0,
  IF(IF(B5=B4, RAND()<0.75, RAND()<0.06), 0,
    MAX(0,
      IF(B5<450,   NORM.INV(RAND(), 52, 8),
      IF(B5<1500,  NORM.INV(RAND(), 32, 6),
      IF(B5<1950,  NORM.INV(RAND(), 16, 4),
                   NORM.INV(RAND(), 27, 7)
    )))))), 1)

```

*(Note on Well 4 → Well 5 Transition: If you want zero overlap between Well 4 finishing and Well 5 starting, set Well 4's `A5` to **`2026-11-10 00:00`** instead of `2026-11-11 00:00`—that way Well 4 finishes on `2026-11-17 00:00`, leaving a clean **10-hour rig skid** before Well 5 spuds at `2026-11-17 10:00`.)*

Want a quick formula to add a Pad Summary tab comparing all 5 wells?Yes

---

**You:**
alright. Do u think it would be realistic than 2 wells were drilled in spring and the rest this fall?

**Gemini:**
It **can** be realistic, with a few important field caveats around **spring breakup** and **how a single pad works**:

1. **Spring Breakup (April–May) Slows Rig Moves, Not Always All Drilling:** In Alberta, road bans and thawing ground during spring breakup (typically late March through May) restrict heavy trucking and rig moves. While active rig counts dip during breakup, rigs already sitting on a dry, gravelled pad or accessible lease sometimes stay put or resume early in spring depending on weather and road bans.

Rig Finder
2. **Same Rig vs. Return Rig:** If all 5 wells share the **same pad (`01-14-048-08W5`)**, drilling 2 wells in spring and 3 in fall means the rig drilled two wells, released or moved off (or paused across breakup/summer), and came back in the fall to finish the remaining three—which happens when capital budgets are split across H1 and H2 or when a completion/frac crew is scheduled in between.
3. **Different Rig / Contractor:** If you use a spring-to-fall split, Row 2 (`Rig: Precision Rig #142` or contractor/report date) is worth checking so the timeline makes operational sense.

If you decide to split the 5 wells between spring and fall, which two wells would you put in spring and what start/end dates do you have in mind?

---

**You:**
ok,so more realistic 2 fall 2025 and the rest fall 2026?   
 should we simlute different rig but same contractor?

**Gemini:**
Yes—**2 wells in Fall 2025 and 3 wells in Fall 2026**, using **two different rig numbers from the same drilling contractor**, is one of the most realistic scenarios in the Alberta oilpatch.

### 1. Why Fall 2025 + Fall 2026 is Very Realistic

* **Annual Capital Budgeting:** Junior producers like Prairie Ridge typically allocate annual drilling budgets in tranches (e.g., a Q4 2025 budget to prove up the pad with 2 wells, followed by a Q4 2026 budget to infill the remaining 3 slots).
* **Pad Infrastructure Reuse:** Because the surface lease, access road, and initial production tie-in were already built in Fall 2025, coming back to the same pad (`01-14-048-08W5`) in Fall 2026 saves hundreds of thousands of dollars in surface construction.
* **No Spring Breakup Conflict:** Both campaigns run during firm fall ground conditions (October–November) before deep winter freeze-up or spring road bans.

### 2. Same Contractor, Different Rig Number (Very Common)

When an operator returns to a pad a year later, they almost always hire the **same drilling contractor** (e.g., **Precision Drilling** or **Ensign Energy Services**) because the contractor already knows the local geology and pad layout, and often holds a multi-well Master Services Agreement (MSA).

However, because the first rig moved off to other clients after Fall 2025, a **different rig number** from that same contractor's fleet (e.g., **Precision Rig #142** in 2025, then **Precision Rig #156** in 2026) is dispatched to finish the pad.

### 3. Updated Pad Timeline & Metadata

| Campaign | Drilling Order | Tab Name | Rig (`Row 2`) | Start Timestamp (`A5`) | End Timestamp (`A173`) | Target TD (`m MD`) | Lateral Speed (`m/hr`) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Phase 1 (Fall 2025)** | **Well 1** | `102_04-14-048-08W5_00` | `Precision Rig #142` | `2025-11-05 06:00` | `2025-11-12 06:00` | `3150` | `24` |
| **Phase 1 (Fall 2025)** | **Well 2** | `100_03-14-048-08W5_00` | `Precision Rig #142` | `2025-11-13 06:00` | `2025-11-20 06:00` | `3200` | `27` |
| *(11-Month Gap)* | *Wells 1 & 2 fracked & producing* | — | *Rig #142 released* | — | — | — | — |
| **Phase 2 (Fall 2026)** | **Well 3** | `100_02-14-048-08W5_00` | `Precision Rig #156` | `2026-11-02 06:00` | `2026-11-09 06:00` | `3250` | `22` |
| **Phase 2 (Fall 2026)** | **Well 4** | `102_13-11-048-08W5_00` | `Precision Rig #156` | `2026-11-10 00:00` | `2026-11-17 00:00` | `3600` | `28` |
| **Phase 2 (Fall 2026)** | **Well 5** | `100_14-11-048-08W5_00` | `Precision Rig #156` | `2026-11-17 10:00` | `2026-11-24 10:00` | `3550` | `26` |

#### Updated Row 2 Text per Campaign:

* **Tabs 1 & 2 (Fall 2025):**
`Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #142 | Formation: Cardium`
* **Tabs 3, 4 & 5 (Fall 2026):**
`Surface Pad: 01-14-048-08W5 | Rig: Precision Rig #156 | Formation: Cardium`

Your formulas for `B6` don't need any changes at all—only the `A5` start dates and `Row 2` rig numbers change for the two 2025 tabs, and your filename `PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx` still matches the completion of the full 5-well pad today.

Want me to generate this complete 2025–2026 5-tab Excel workbook now?Yes

---

**You:**
could you do a few checks to confirm my synthetic file seems to reproduce a realistic drill log file as we said?
(I attach my file)

**Gemini:**
```
import pandas as pd
import openpyxl

filepath = 'PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx'
xls = pd.ExcelFile(filepath)
print("Sheet names:", xls.sheet_names)

wb = openpyxl.load_workbook(filepath, data_only=False)
wb_val = openpyxl.load_workbook(filepath, data_only=True)

for sheet in xls.sheet_names:
    ws = wb[sheet]
    ws_v = wb_val[sheet]
    print(f"\n--- {sheet} ---")
    print("Row 1:", ws['A1'].value)
    print("Row 2:", ws['A2'].value)
    print("Row 4 headers:", ws['A4'].value, "|", ws['B4'].value)
    print("Row 6 formula:", ws['B6'].value)
    
    df = pd.read_excel(filepath, sheet_name=sheet, skiprows=3)
    print(f"Shape: {df.shape}")
    print(df.head(3))
    print(df.tail(3))

```

```
import numpy as np
import matplotlib.pyplot as plt

summary = []
fig, ax = plt.subplots(figsize=(10, 5))

for i, sheet in enumerate(xls.sheet_names):
    df = pd.read_excel(filepath, sheet_name=sheet, skiprows=3)
    df['Date/Time (Local)'] = pd.to_datetime(df['Date/Time (Local)'])
    
    # Check hourly continuity
    diffs = df['Date/Time (Local)'].diff().dropna()
    non_1h = (diffs != pd.Timedelta(hours=1)).sum()
    
    # Check monotonic depth
    neg_rop = (df['Measured Depth (m MD)'].diff().dropna() < 0).sum()
    
    # Check ROP column vs diff
    calc_rop = df['Measured Depth (m MD)'].diff().fillna(0).round(1)
    rop_mismatch = (np.abs(calc_rop - df['Rate of Penetration (m/hr ROP)']) > 0.05).sum()
    
    # Pause stats (excluding row 0)
    rop_active = df['Rate of Penetration (m/hr ROP)'].iloc[1:]
    zero_hrs = (rop_active == 0).sum()
    
    # Consecutive zero streaks
    is_zero = (rop_active == 0).astype(int)
    streaks = is_zero.groupby((is_zero != is_zero.shift()).cumsum()).sum()
    zero_streaks = streaks[streaks > 0].tolist()
    
    # Phase stats
    p1 = df[(df['Measured Depth (m MD)'] > 0) & (df['Measured Depth (m MD)'] < 450)]['Rate of Penetration (m/hr ROP)']
    p2 = df[(df['Measured Depth (m MD)'] >= 450) & (df['Measured Depth (m MD)'] < 1500)]['Rate of Penetration (m/hr ROP)']
    p3 = df[(df['Measured Depth (m MD)'] >= 1500) & (df['Measured Depth (m MD)'] < 1950)]['Rate of Penetration (m/hr ROP)']
    p4 = df[df['Measured Depth (m MD)'] >= 1950]['Rate of Penetration (m/hr ROP)']
    
    summary.append({
        'Tab': sheet,
        'Start': df['Date/Time (Local)'].min(),
        'End': df['Date/Time (Local)'].max(),
        'Hours': len(df) - 1,
        'Final Depth (m)': df['Measured Depth (m MD)'].max(),
        'Zero Hrs': zero_hrs,
        'Pause Streaks': zero_streaks,
        'Avg Active ROP': round(rop_active[rop_active > 0].mean(), 1),
        'Time Gap Err': non_1h,
        'Neg ROP Err': neg_rop,
        'ROP Col Err': rop_mismatch
    })
    
    # Plot elapsed hours vs depth
    elapsed = (df['Date/Time (Local)'] - df['Date/Time (Local)'].min()).dt.total_seconds() / 3600.0
    ax.plot(elapsed, df['Measured Depth (m MD)'], label=f"{sheet} (TD: {df['Measured Depth (m MD)'].max()}m)", linewidth=2)

sum_df = pd.DataFrame(summary)
print(sum_df.to_string(index=False))

ax.invert_yaxis()
ax.set_title("Prairie Ridge Pembina Pad (01-14-048-08W5) — Time vs. Depth Curves")
ax.set_xlabel("Elapsed Hours from Spud")
ax.set_ylabel("Measured Depth (m MD)")
ax.grid(True, linestyle='--', alpha=0.5)
ax.legend()
plt.tight_layout()
plt.savefig('depth_curves.png', dpi=150)

```

![0020-synthetic-data-check-drill-chart.png](0020-synthetic-data-check-drill-chart.png)
```
# Check the surface casing pause depth and exact details around 450m, plus overlap between Well 4 and Well 5
for sheet in xls.sheet_names:
    df = pd.read_excel(filepath, sheet_name=sheet, skiprows=3)
    df['is_zero'] = df['Rate of Penetration (m/hr ROP)'] == 0
    # Find long pauses (>= 8 hours)
    df['group'] = (df['is_zero'] != df['is_zero'].shift()).cumsum()
    pauses = df[df['is_zero']].groupby('group').agg(
        start_time=('Date/Time (Local)', 'first'),
        end_time=('Date/Time (Local)', 'last'),
        hours=('is_zero', 'count'),
        depth=('Measured Depth (m MD)', 'first')
    )
    long_pauses = pauses[pauses['hours'] >= 5]
    print(f"\n=== {sheet} (Long Pauses >= 5 hrs) ===")
    print(long_pauses.to_string(index=False))

```

Your workbook (`PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx`) looks **remarkably authentic**—the headers, metadata blocks, 0.1 m depth increments, ROP calculations, surface casing pauses right at \~450 m, and multi-hour downtime blocks all line up like a genuine Pason EDR / MWD contractor log.

Here is a full audit of what works cleanly and **two minor timeline anomalies** worth fixing if you want 100% operational perfection.

### 1. Structural & Data Integrity Audit (Passed)

* **Zero Formula / Continuity Errors:** Every tab has unbroken 1-hour timestamp intervals (`0` time gaps), strictly monotonic depths (`0` negative ROPs), and exact consistency between `Measured Depth (m MD)` and your added `Rate of Penetration (m/hr ROP)` column (`0` rounding mismatches).
* **Realistic Surface Casing Flatlines:** All 5 wells cleanly hit a **11–16 hour casing/cementing pause right at 450.0 m** (450.2 m on Well 5), followed by realistic 3–14 hour bit trips and directional tool runs deeper in the hole.
* **Rig & Metadata Consistency:** Tabs 1–2 (`2025`) properly credit `Precision Rig #142`, and Tabs 3–5 (`2026`) properly switch to `Precision Rig #156` on the same `01-14-048-08W5` surface pad.

| Tab Name | Rig | Start Timestamp | End Timestamp | Active Hrs | Final Depth | Avg Active ROP | Surface Casing Pause |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `102_04-14-048-08W5_00` | Rig #142 | `2025-10-18 06:00` | `2025-10-25 00:00` | 162 hrs | **3,167.6 m** | 25.5 m/hr | 14 hrs @ 450.0 m |
| `100_03-14-048-08W5_00` | Rig #142 | `2025-10-26 10:00` | `2025-11-01 21:00` | 155 hrs | **3,208.9 m** | 28.1 m/hr | 11 hrs @ 450.0 m |
| `100_02-14-048-08W5_00` | Rig #156 | `2026-11-03 10:00` | `2026-11-10 20:00` | 178 hrs | **3,262.6 m** | 24.7 m/hr | 14 hrs @ 450.0 m |
| `102_13-11-048-08W5_00` | Rig #156 | `2026-11-11 14:00` | `2026-11-19 15:00` | 193 hrs | **3,607.2 m** | 27.3 m/hr | 13 hrs @ 450.0 m |
| `100_14-11-048-08W5_00` | Rig #156 | `2026-11-19 10:00` | `2026-11-24 05:00` | 115 hrs | **2,407.6 m** | 28.3 m/hr | 16 hrs @ 450.2 m |

### 2. Visual Depth-vs-Time Curve Check

Plotting all 5 wells from spud shows clean geological phase transitions—steep fast surface drilling (`0–450 m`), the flat surface casing shelf (`450 m`), steady vertical progress (`450–1,500 m`), a gentler slope through the curve (`1,500–1,950 m`), and steady horizontal lateral drilling (`1,950 m+`):

### 3. Two Subtle Realism Catch-Points to Consider

1. **5-Hour Timestamp Overlap Between Well 4 and Well 5:**

* Well 4 (`102_13-11-048-08W5_00`) finishes drilling at **`2026-11-19 15:00`**.
* Well 5 (`100_14-11-048-08W5_00`) starts drilling at **`2026-11-19 10:00`**—meaning *Precision Rig #156* would physically be drilling two holes at the exact same time for 5 hours.
* **Easy Fix:** Shift Well 5's timestamps forward by \~12–15 hours (e.g., starting `2026-11-20 02:00` after a realistic 11-hour rig skid), or trim the last few hours off Well 4 if it already hit TD.
2. **Well 5 (`100_14-11-048-08W5_00`) is Currently Mid-Lateral (Work-in-Progress):**

* Notice that Well 5 stops at **`2,407.6 m MD`** on **`2026-11-24 05:00`** (just a few hours ago today), whereas Wells 1–4 all drilled to full TD (`3,167 m – 3,607 m`).
* **Note:** If your goal is to simulate a **live/active drilling report exported today while Well 5 is still actively drilling its Cardium horizontal leg**, stopping at `2,407.6 m` on Nov 24 at 05:00 is actually *hyper-realistic* for a daily morning MWD report! Only extend it to `~3,550 m` if you intended all 5 wells to already be finished.

Want me to fix the 5-hour overlap on Well 5 and return a cleaned .xlsx file?

---

My updated file: (PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx)[./PrairieRidge_01-14-048-08W5_MWD_DepthTime_2026-11-24.xlsx]

