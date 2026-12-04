# Development Document – Dashboard Page 1 (Shipment Cost)

Project: Ocean Freight Cost Dashboard
Page: 1 – Shipment Cost (main page)
Tool: Power BI Desktop, published to Power BI Service
Related files: `04_layout/Page_Layout.md`, `05_theme/Corporate_Theme.json`, `02_dax/*.dax`, `01_power_query/*.pq`

---

## 1. Purpose

Page 1 lets a procurement user choose a lane, a mode, and a weight, and see:

- the lowest complete shipment cost (total excludes bunker and PSS);
- which provider the rate sheet awards for that lane;
- the cost breakdown for that rate;
- the status of the quote, including any routing conflict or missing charge.

Pages 2 and 3 (FCL and LCL rate tables) are specified in `04_layout/Page_Layout.md` and are not covered here.

---

## 2. Business rules the page must follow

| # | Rule | How the page enforces it |
|---|---|---|
| R1 | Only long-term rates valid today are used | Power Query filter in `Fct_FCL` and `Fct_LCL` |
| R2 | Only the provider shown in the rate sheet is displayed; a routing mismatch is flagged | `Shipment Provider`, `Quote Status`, routing flag columns |
| R3 | Total = freight + origin + destination + customs | `FCL Total Quote USD`, `LCL Total USD` |
| R4 | Bunker and PSS are excluded from the total and shown separately | Separate cards and breakdown lines |
| R5 | The user enters weight only; CBM is calculated per rate | `Weight kg` parameter; `Chargeable WM CBM`, `CBM Used Ocean`, `CBM Used Trucking` |
| R6 | FCL is offered only at 15,000 kg (15 t) or more | `FCL Min Weight kg`, `FCL Enabled`, `Effective Mode` |
| R7 | LCL cost depends on weight and zones; FCL cost does not depend on weight | Measure design in `03_Measures.dax` |
| R8 | Customs clearance is included in the total | Customs in both total measures |

---

## 3. Canvas

| Setting | Value |
|---|---|
| Page size | Custom, 1280 × 720 px (16:9) |
| Page background | `#F4F6F9` (set in theme) |
| Page padding | 0 on all sides; all objects are placed with the grid in section 4 |
| Display | Fit to page on mobile is not used; this page is for desktop |
| Page name | `Shipment Cost` |
| Tooltip | Off for the page; visuals have their own tooltips |

Steps:
1. Open Power BI Desktop, then **View > Page view > Actual size** off.
2. **Format page** pane > **Page information** > **Page size** > **Custom** > width `1280`, height `720`.
3. Rename the page to `Shipment Cost`.
4. Apply the theme: **View > Themes > Browse for themes** > `Corporate_Theme.json`.
5. In **Format page**, confirm **Background** is `#F4F6F9`, transparency 0%.

---

## 4. Grid and object placement

All positions are in pixels from the top-left corner: x, y, width, height.

| # | Object | Type | x | y | w | h | Style |
|---|---|---|---|---|---|---|---|
| 1 | Header bar | Rectangle | 0 | 0 | 1280 | 56 | Fill `#1F3864`, no border |
| 2 | Title text | Text box | 16 | 12 | 600 | 32 | "Ocean Freight Cost", Segoe UI Semibold 20 pt, `#FFFFFF` |
| 3 | Subtitle text | Text box | 16 | 36 | 700 | 16 | "Procurement · Currency USD", Segoe UI 10 pt, `#B6CDDD` |
| 4 | Refresh text | Text box | 1000 | 18 | 264 | 20 | "Refreshed: [date]", right-aligned, Segoe UI 10 pt, `#FFFFFF` |
| 5 | Mode slicer | Slicer (tile) | 12 | 64 | 236 | 50 | Tiles, selected fill `#1F3864`, text `#FFFFFF` |
| 6 | Origin country | Slicer (dropdown) | 12 | 120 | 236 | 60 | Dropdown |
| 7 | Origin port | Slicer (dropdown) | 12 | 190 | 236 | 60 | Dropdown |
| 8 | Destination country | Slicer (dropdown) | 12 | 260 | 236 | 60 | Dropdown |
| 9 | Destination port | Slicer (dropdown) | 12 | 330 | 236 | 60 | Dropdown |
| 10 | Container size | Slicer (tile) | 12 | 400 | 236 | 60 | Tiles (FCL only) |
| 11 | Origin zone | Slicer (dropdown) | 12 | 470 | 116 | 60 | Dropdown (LCL only) |
| 12 | Destination zone | Slicer (dropdown) | 132 | 470 | 116 | 60 | Dropdown (LCL only) |
| 13 | Weight | What-if slider | 12 | 540 | 236 | 60 | Slider, min 1, max 30000 |
| 14 | CBM (per rate) | Card | 12 | 610 | 236 | 60 | Read-only, see section 7 |
| 15 | Ship date | Slicer (date) | 260 | 64 | 240 | 50 | Between, default today |
| 16 | Shipment cost card | Card | 270 | 120 | 330 | 170 | See section 6 |
| 17 | Provider & status card | Multi-row card | 610 | 120 | 658 | 170 | See section 6 |
| 18 | Cost breakdown | Bar chart | 270 | 300 | 998 | 220 | See section 6 |
| 19 | Checks card | Multi-row card | 270 | 530 | 998 | 170 | See section 6 |

Notes on the grid:
- Left column (slicers): x = 12, width = 236; gap between slicers = 10 px.
- Two zone slicers share the row at y = 470: widths 116 each, with a 0 px gap between them and x = 132 for the second slicer.
- Right area starts at x = 270 and ends at x = 1268 (right margin 12 px).
- Vertical gap between right-hand blocks = 10 px.

Steps:
1. Insert a **Shape > Rectangle** for object 1; set size and fill from the table.
2. Insert **Text box** objects 2–4.
3. Insert each slicer and set its position and size in **Format visual > General > Properties** (x, y, width, height).
4. Insert cards and visuals, then set positions.
5. Use **View > Snap to grid** and **Align** tools to check alignment against the table.

---

## 5. Colours, fonts and format rules

The theme sets most of these. Set anything the theme does not cover by hand.

| Element | Fill | Border | Text colour | Font | Size |
|---|---|---|---|---|---|
| Page background | `#F4F6F9` | – | – | – | – |
| Header bar | `#1F3864` | none | `#FFFFFF` | Segoe UI Semibold | title 20, subtitle 10 |
| Visual card (default) | `#FFFFFF` | `#D8DEE6`, 1 px, radius 6 | `#1F2937` | Segoe UI | 10 |
| Visual title | – | – | `#1F3864` | Segoe UI Semibold | 12 |
| Slicer header | – | – | `#1F3864` | Segoe UI Semibold | 10 |
| Slicer item | `#FFFFFF` | `#D8DEE6` | `#1F2937` | Segoe UI | 10 |
| Slicer tile – selected | `#1F3864` | `#1F3864` | `#FFFFFF` | Segoe UI Semibold | 10 |
| Slicer tile – not selected | `#FFFFFF` | `#D8DEE6` | `#6B7280` | Segoe UI | 10 |
| Cost card (hero) | `#1F3864` | none | `#FFFFFF` (value), `#C2DAE9` (label) | Segoe UI Semibold | value 36, label 12 |
| Provider & status card | `#FFFFFF` | `#D8DEE6` | `#1F2937` | Segoe UI | 11 |
| Warning state (status) | `#FFF4D6` | left border 4 px `#C98A00` | `#7A5400` | Segoe UI | 11 |
| OK state (status) | `#FFFFFF` | left border 4 px `#2E7D32` | `#2E7D32` | Segoe UI Semibold | 11 |
| Error state (status) | `#FFFFFF` | left border 4 px `#B42318` | `#B42318` | Segoe UI Semibold | 11 |
| Breakdown bars | Series 1 `#1F3864`, 2 `#0F6E7A`, 3 `#4A90A4`, 4 `#C98A00` | – | `#4B5563` | Segoe UI | 10 |
| PSS and bunker (excluded) | – | – | `#6B7280`, italic | Segoe UI | 10 |
| Checks card value | – | – | `#1F3864` | Segoe UI Semibold | 18 |
| Checks card label | – | – | `#4B5563` | Segoe UI | 10 |

Number formats:

| Value | Format string |
|---|---|
| USD amounts | `$#,##0.00` |
| Weight (kg) | `#,##0` and `" kg"` |
| CBM | `0.000` and `" CBM"` |
| Weight in tons | `0.00" t"` |
| Dates | `dd-MMM-yyyy` |
| Counts | `#,##0` |

---

## 6. Visual specifications

### 6.1 Shipment cost card (object 16)

| Setting | Value |
|---|---|
| Visual type | Card (new card visual) |
| Field | Measure `Shipment Cost (USD)` |
| Category label | Text "Lowest complete quote (USD)" |
| Format > Callout value | Font Segoe UI Semibold, 36 pt, `#FFFFFF`, format `$#,##0.00`, display units None |
| Format > Category label | Font Segoe UI, 12 pt, `#C2DAE9` |
| Format > Background | `#1F3864`, transparency 0 |
| Format > Border | Off |
| Format > Padding | 16 px all sides |
| Blank value | Show "–" by setting **Callout value > Text** via a measure if required, or leave blank |

Add a second line under the card as a separate **Multi-row card** (or text box) bound to:
- `Shipment Provider` — label "Provider"
- `Quote Status` — label "Status"

These sit in object 17 (see 6.2).

### 6.2 Provider and status card (object 17)

| Setting | Value |
|---|---|
| Visual type | Multi-row card |
| Fields | `Shipment Provider`, `Quote Status`, `Bunker Note` |
| Format > Values | Segoe UI, 11 pt, `#1F2937` |
| Format > Category labels | Segoe UI Semibold, 10 pt, `#1F3864` |
| Format > Background | `#FFFFFF` |
| Format > Border | `#D8DEE6`, radius 6 |
| Conditional colour | Use a text colour rule on `Quote Status`: if the text starts with "Lowest" → `#2E7D32`; otherwise `#C98A00` |

Add a second text box under the card (same position group) with the value of `FCL Availability Note` when `[Effective Mode] = "LCL"` and `[Selected Mode] = "FCL"` — set it up as a visual with **Show when** via conditional visibility, or simply show the measure in the multi-row card and keep it.

### 6.3 Cost breakdown (object 18)

| Setting | Value |
|---|---|
| Visual type | Clustered bar chart (horizontal) |
| Axis (category) | A calculated table `Breakdown` (see section 9.2) with four rows: Ocean freight, Origin charges, Destination charges, Customs |
| Values | Measure `Breakdown Amount USD` |
| Data colours | Ocean `#1F3864`, Origin `#0F6E7A`, Destination `#4A90A4`, Customs `#C98A00` (set per category by conditional colour, or per series) |
| Data labels | On, outside end, `$#,##0.00`, Segoe UI 10 pt, `#1F2937` |
| X axis | Off |
| Gridlines | Off |
| Title | "Cost breakdown – lowest rate" |
| Background | `#FFFFFF` |

Below the chart, add a text box (position x 270, y 486, w 998, h 36) with this text, updated with measures:
`PSS (not included): [BD PSS USD] · IMO bunker (not included): [BD Bunker USD]`

Use a card per item, or a single text box with a measure, depending on preference.

### 6.4 Checks card (object 19)

| Setting | Value |
|---|---|
| Visual type | Multi-row card |
| Fields | `FCL Rate Count` (or `LCL Rate Count`, see 9.1), `FCL Complete Rate Count`, `FCL Routing Conflict Count`, `Origin Customs Missing Rows`, `Rates Valid Today` |
| Labels | "Rates found", "Complete totals", "Routing conflicts", "Origin customs missing", "Rates valid today" |
| Values | Segoe UI Semibold, 18 pt, `#1F3864` |
| Category labels | Segoe UI, 10 pt, `#4B5563` |
| Background | `#FFFFFF`, border `#D8DEE6` |
| Conditional colour | "Routing conflicts" value `#C98A00` when greater than 0 |

Note: `FCL Rate Count` and `LCL Rate Count` are mode-specific. Show the one for the selected mode. Use a measure `Rate Count` (section 9.2) if you want a single card.

### 6.5 Mode slicer (object 5)

| Setting | Value |
|---|---|
| Field | `Ship_Mode[Mode]` |
| Style | Tile |
| Selection | Single select; no "Select all" |
| Default | FCL. If weight is below 15,000 kg, the FCL tile stays visible but `Effective Mode` returns LCL |
| Header | Hidden |
| Tile colours | Selected `#1F3864`, not selected `#FFFFFF` with `#D8DEE6` border |

### 6.6 Country and port slicers (objects 6–9)

| Slicer | Field | Style | Notes |
|---|---|---|---|
| Origin country | `Dim_OriginCountry[CountryName]` | Dropdown, single select | Filters origin port |
| Origin port | `Dim_OriginPort[OriginPortLabel]` | Dropdown, single select | Shows "CODE - name" |
| Destination country | `Dim_DestCountry[CountryName]` | Dropdown, single select | Filters destination port |
| Destination port | `Dim_DestPort[DestPortLabel]` | Dropdown, single select | Shows "CODE - name" |

Set the slicer header text to "Origin country", "Origin port", "Destination country", "Destination port".

Single-select is required so that one lane is priced at a time.

### 6.7 Container size slicer (object 10)

| Setting | Value |
|---|---|
| Field | `Dim_ContainerSize[Size]` |
| Style | Tile, single select |
| Header | "Container size (FCL)" |
| Visibility | Hide when `Effective Mode` is LCL (use a bookmark or a visual-level rule, see section 8) |

### 6.8 Zone slicers (objects 11–12)

| Slicer | Field | Style | Header |
|---|---|---|---|
| Origin zone | `OriginZone[Zone]` | Dropdown, single select | "Origin zone (LCL)" |
| Destination zone | `DestZone[Zone]` | Dropdown, single select | "Destination zone (LCL)" |

The zone tables also contain `Distance band`. Use it as the display column if you prefer labels such as "1 · 0–100 km (12 h)".

Hide the zone slicers when `Effective Mode` is FCL.

### 6.9 Weight slider (object 13)

| Setting | Value |
|---|---|
| Field | `Weight kg` parameter (What-if) |
| Min / max / step | 1 / 30000 / 1 |
| Default | 1500 |
| Header | "Shipment weight (kg)" |
| Input | Slider with a numeric entry box |
| Format | `#,##0` |

Under the slider, place a text card bound to `Weight Tons` (format `0.00" t"`). Place the FCL note (`FCL Availability Note`) in the Provider & status card (6.2), not under the slider, because the slider occupies its full slot.

### 6.10 CBM card (object 14)

| Setting | Value |
|---|---|
| Visual type | Multi-row card (read-only) |
| Fields | `CBM Used Ocean`, `CBM Used Trucking` |
| Labels | "CBM (ocean, kg ÷ 1000)", "CBM (US trucking, kg ÷ 333)" |
| Background | `#EEF5F7` (light teal) |
| Value colour | `#1F3864`, Segoe UI Semibold, 14 pt |
| Blank value | `CBM Used Trucking` is blank for non-US lanes; the card shows "–" |

The CBM card is not an input. Users cannot edit it.

### 6.11 Ship date slicer (object 15)

| Setting | Value |
|---|---|
| Field | `ShipDate[Date]` |
| Style | Between |
| Default | Today (set by the measure `Ship Date`, which falls back to TODAY()) |
| Header | "Ship date" |

---

## 7. Measures used on Page 1

All measures are placed in the `_Measures` table and are defined in `02_dax/03_Measures.dax`. Measures marked **NEW** are added in section 9.

| Object | Measure | Defined in | Purpose |
|---|---|---|---|
| 16 | `Shipment Cost (USD)` | 03_Measures | Lowest complete total for the selected mode |
| 17 | `Shipment Provider` | 03_Measures | Provider of the lowest total |
| 17 | `Quote Status` | 03_Measures | Status message |
| 17 | `Bunker Note` | 03_Measures | Footer note |
| 17 | `FCL Availability Note` | 03_Measures | Weight rule message |
| 18 | `Breakdown Amount USD` | **NEW** (9.2) | Amount for the selected category |
| 18 | `BD PSS USD`, `BD Bunker USD` | **NEW** (9.2) | Excluded items for the text line |
| 19 | `FCL Rate Count`, `LCL Rate Count` | 03_Measures | Rates found |
| 19 | `FCL Complete Rate Count`, `LCL Complete Rate Count` | 03_Measures | Complete totals |
| 19 | `FCL Routing Conflict Count` | 03_Measures | Routing conflicts |
| 19 | `Origin Customs Missing Rows` | 03_Measures | Customs gaps |
| 19 | `Rates Valid Today` | 03_Measures | Data check |
| 14 | `CBM Used Ocean`, `CBM Used Trucking` | 03_Measures | Calculated CBM |
| 13 | `Weight kg Value`, `Weight Tons` | parameter / 03_Measures | Weight input and display |
| 5 | `Effective Mode` | 03_Measures | Mode actually used |
| all | `Selected Mode` | 03_Measures | Raw slicer value |

---

## 8. Interactions, bookmarks and visibility

### 8.1 Visual interactions (Format > Edit interactions)

| Source | Target | Setting |
|---|---|---|
| Origin country | Origin port, destination country, destination port, all visuals | Filter |
| Origin port | Destination country, destination port, all visuals | Filter |
| Destination country | Destination port, all visuals | Filter |
| Destination port | All visuals | Filter |
| Mode, container size, zones, weight, ship date | All visuals | Filter or highlight as listed in each row |
| Any slicer | Breakdown visual | Filter |

Set the breakdown and checks visuals to **Filter** from slicers, not **None**, so they update with the lane.

### 8.2 Hiding slicers by mode

Slicers cannot be hidden by a measure. Use one of these options:

**Option A (recommended): two bookmarks**
1. Set Mode = FCL. Show container size; hide zone slicers. Select **View > Bookmarks > Add**. Name: `Mode FCL`.
2. Set Mode = LCL. Hide container size; show zone slicers. Add a bookmark named `Mode LCL`.
3. Use **Mode slicer > On select > Bookmark** if the Power BI release supports it, or add two buttons that apply each bookmark.

**Option B: keep all slicers visible.** Grey out is not possible; the note text explains which fields apply to the selected mode. This is the simplest option.

### 8.3 Pages 2 and 3 use the flag measures

`FCL Show Flag` and `LCL Show Flag` are set as visual-level filters (value = 1) on the FCL and LCL rate tables.

---

## 9. New measures (add to `_Measures`)

### 9.1 Mode-aware counts

```DAX
Rate Count =
SWITCH(
    [Effective Mode],
    "FCL", [FCL Rate Count],
    "LCL", [LCL Rate Count]
)
```

### 9.2 Lowest-rate breakdown (required for the breakdown chart)

Problem: the component measures such as `FCL Freight USD` sum every rate on the page. The breakdown must show the rate that gives the lowest total, so these new measures find that rate and filter to it.

```DAX
// RateID of the lowest FCL total after the slicers
Best FCL RateID =
VAR m = [FCL Lowest Total USD]
RETURN
IF(
    ISBLANK(m),
    BLANK(),
    CALCULATE(
        MIN(Fct_FCL[RateID]),
        FILTER(Fct_FCL, Fct_FCL[FCL Total Quote USD] = m)
    )
)

// RateID of the lowest LCL total after the slicers
Best LCL RateID =
VAR m = [LCL Lowest Total USD]
RETURN
IF(
    ISBLANK(m),
    BLANK(),
    CALCULATE(
        MIN(Fct_LCL[RateID]),
        FILTER(Fct_LCL, [LCL Total USD] = m)
    )
)

// Breakdown category amounts for the lowest rate
BD Ocean USD =
SWITCH(
    [Effective Mode],
    "FCL", CALCULATE(SUM(Fct_FCL[OceanFreightUSD]), Fct_FCL[RateID] = [Best FCL RateID]),
    "LCL", CALCULATE([LCL Ocean USD], Fct_LCL[RateID] = [Best LCL RateID])
)

BD Origin USD =
SWITCH(
    [Effective Mode],
    "FCL", CALCULATE([FCL Origin Charges USD], Fct_FCL[RateID] = [Best FCL RateID]),
    "LCL", CALCULATE(
        [LCL Origin BL USD] + [LCL Origin WM Charge USD] + [LCL Origin Trucking USD],
        Fct_LCL[RateID] = [Best LCL RateID])
)

BD Destination USD =
SWITCH(
    [Effective Mode],
    "FCL", CALCULATE([FCL Destination Charges USD], Fct_FCL[RateID] = [Best FCL RateID]),
    "LCL", CALCULATE(
        [LCL Dest BL USD] + [LCL Dest WM Charge USD] + [LCL Dest Trucking USD],
        Fct_LCL[RateID] = [Best LCL RateID])
)

BD Customs USD =
SWITCH(
    [Effective Mode],
    "FCL", CALCULATE([FCL Customs USD], Fct_FCL[RateID] = [Best FCL RateID]),
    "LCL", CALCULATE([LCL Customs USD], Fct_LCL[RateID] = [Best LCL RateID])
)

BD PSS USD =
SWITCH(
    [Effective Mode],
    "FCL", CALCULATE([FCL PSS USD (separate)], Fct_FCL[RateID] = [Best FCL RateID]),
    "LCL", CALCULATE([LCL PSS USD (separate, basis to confirm)], Fct_LCL[RateID] = [Best LCL RateID])
)

BD Bunker USD =
SWITCH(
    [Effective Mode],
    "FCL", CALCULATE([FCL Bunker USD (not included)], Fct_FCL[RateID] = [Best FCL RateID]),
    "LCL", CALCULATE([LCL Bunker USD (not included)], Fct_LCL[RateID] = [Best LCL RateID])
)
```

### 9.3 Breakdown table (calculated table)

```DAX
Breakdown =
DATATABLE(
    "Category", STRING,
    "Order", INTEGER,
    {
        {"Ocean freight", 1},
        {"Origin charges", 2},
        {"Destination charges", 3},
        {"Customs clearance", 4}
    }
)

Breakdown Amount USD =
SWITCH(
    SELECTEDVALUE(Breakdown[Category]),
    "Ocean freight", [BD Ocean USD],
    "Origin charges", [BD Origin USD],
    "Destination charges", [BD Destination USD],
    "Customs clearance", [BD Customs USD]
)
```

Use `Breakdown[Category]` as the chart axis, sorted by `Order`.

### 9.4 Total check

Add this measure and use it for a hidden test. It must equal the breakdown sum.

```DAX
Breakdown Check =
VAR total = [Shipment Cost (USD)]
VAR parts = [BD Ocean USD] + [BD Origin USD] + [BD Destination USD] + [BD Customs USD]
RETURN
IF(ISBLANK(total), BLANK(), IF(ABS(total - parts) < 0.01, "OK", "Mismatch"))
```

---

## 10. Build steps in order

1. Create the report, set the canvas to 1280 × 720, and name the page `Shipment Cost` (section 3).
2. Apply the corporate theme (section 3, step 4).
3. Add the header bar and the three text boxes (section 4, objects 1–4).
4. Add the What-if parameter `Weight kg` (step 5 of the README).
5. Add the calculated tables `Ship_Mode`, `Dim_ContainerSize`, `OriginZone`, `DestZone`, `ShipDate`, `Breakdown` (`02_dax/01_Tables_and_Parameters.dax` and section 9.3).
6. Confirm relationships (`02_dax/04_Relationships.md`).
7. Add the calculated columns to `Fct_FCL` (`02_dax/02_Calculated_Columns.dax`).
8. Add all measures from `02_dax/03_Measures.dax` to `_Measures`, then add the new measures in section 9.
9. Add the mode slicer (object 5) and set the default to FCL.
10. Add the country and port slicers (objects 6–9), single select.
11. Add the container and zone slicers (objects 10–12).
12. Add the weight slider (object 13) and the CBM card (object 14).
13. Add the ship date slicer (object 15).
14. Add the cost card (object 16) and the provider and status card (object 17).
15. Add the breakdown chart (object 18) and the text line under it.
16. Add the checks card (object 19).
17. Set visual interactions (section 8.1).
18. Create the two mode bookmarks (section 8.2, option A) or accept option B.
19. Run the test cases in section 11.
20. Publish to the Power BI Service and set the dataset credentials for SharePoint (README step 1).

---

## 11. Test cases

| # | Test | Steps | Expected result |
|---|---|---|---|
| T1 | Default load | Open the page | Mode FCL, weight 1500 kg. `Effective Mode` = LCL. Status shows the FCL note. Cost card shows an LCL total or "–" if zones are not set |
| T2 | FCL threshold | Set weight to 14,999 | FCL tile selected → `Effective Mode` = LCL; note visible |
| T3 | FCL at threshold | Set weight to 15,000 | `Effective Mode` = FCL; container size slicer enabled; cost card shows FCL total |
| T4 | FCL flat with weight | Choose FCL; change weight from 15,000 to 20,000 | FCL total does not change |
| T5 | LCL weight | Choose LCL; change weight from 500 to 1,500 | LCL total rises; `CBM Used Ocean` = weight ÷ 1000 |
| T6 | US trucking CBM | Choose a lane with a US origin or destination | `CBM Used Trucking` = weight ÷ 333; otherwise "–" |
| T7 | Zones | Clear both zone slicers in LCL mode | Cost card shows a status message; no error |
| T8 | Lane with no rates | Pick a country pair with no rates | Cost card shows "–"; status shows "No current rate for this lane" |
| T9 | Breakdown ties out | Pick any lane | `Breakdown Check` = "OK" |
| T10 | Exclusions | Pick any lane | PSS and bunker appear only in the text line and not in the total |
| T11 | Routing conflict | Pick a lane where `FCL Routing Conflict Count` or `LCL Routing Flag` shows a conflict | `Routing conflicts` > 0 and status shows the warning colour |
| T12 | Provider | Pick a lane | `Shipment Provider` equals the lowest-total rate's provider |
| T13 | Date | Set ship date to a date with no PSS period | PSS shows "–" in the text line; total unchanged |
| T14 | Refresh | Click Refresh | No errors; counts change only if the source changes |
| T15 | Visual errors | Scan all visuals | No "(Blank)", "Cannot find", or error icons |

---

## 12. Acceptance criteria

The page is accepted when:

1. All test cases T1–T15 pass.
2. The layout matches section 4 within 4 px for every object.
3. Colours match section 5; no default Power BI blue remains.
4. The total never includes PSS or bunker.
5. FCL is not offered below 15,000 kg.
6. Each rate's CBM is calculated from weight only; no volume input exists.
7. The breakdown and total agree on every lane tested.
8. The page loads in under 3 seconds with the full dataset.

---

## 13. Naming and housekeeping

| Item | Convention |
|---|---|
| Page | `Shipment Cost` |
| Visual titles | Sentence case, as in section 6 |
| Measures | Title case with spaces; prefix `BD` for breakdown measures; `FCL` or `LCL` prefix for mode-specific measures |
| Hidden measures | Hide helper measures such as `Best FCL RateID` and `Best LCL RateID` (right-click > Hide in report view) |
| Bookmarks | `Mode FCL`, `Mode LCL` |

Hide all columns that are not used on a visual, to keep the field list clean for report authors.

---

## 14. Performance notes

- The fact tables hold roughly 2,000 rows before the valid-date filter (about 1,400 FCL and 660 LCL), so measures should be fast. The count after filtering will be lower; check it with `Rates Valid Today` after the first load. The `MINX` and `FILTER` measures in section 9.2 iterate the fact tables once per visual refresh.
- Keep the breakdown measures out of the rate tables on Pages 2 and 3, which use row-level measures instead.
- If refresh slows, move the calculated columns in `Fct_FCL` into Power Query.

---

## 15. Open items that affect this page

| # | Item | Effect on Page 1 |
|---|---|---|
| O1 | Origin export customs not confirmed | `Origin Customs Missing Rows` may be non-zero for every lane; totals may be understated |
| O2 | LCL PSS basis (per W/M or per shipment) | The PSS text line may need a correction |
| O3 | December bunker model | Bunker stays excluded; the text line says so |
| O4 | Whether LCL remains available at 15,000 kg and above | Mode tile behaviour may change |
| O5 | Whether back-up awards are shown | Affects the lowest-total rate and the provider |
| O6 | Refresh of `FxTable` | Totals change when exchange rates change |

Confirm O1 and O4 before the page is published to users.
