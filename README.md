<a id="h-top"></a>

# Coating Control Centre: User Guide

Version B0.2 r2 · Revised 26 December 2026 · Owner: Dynamic Technologies (Pvt) Ltd

**For:** coating inspectors, QA/QC engineers, project engineers and supervisors.
**Scope:** recording and screening coating work. It does not replace the project specification, the product TDS, the standards or an authorised engineer's decision.

[Demo Mode](#h-demo) · [Quick start](#h-quick) · [Workflow](#h-flow) · [Overview](#h-overview) · [Climate](#h-climate) · [Surface](#h-surface) · [Designer](#h-design) · [Paint quantity](#h-pq) · [Products](#h-products) · [WFT](#h-wft) · [DFT](#h-dry) · [Inspection](#h-itp) · [Maintenance](#h-maint) · [QA guide](#h-qa) · [Saving and reports](#h-save) · [Troubleshooting](#h-trouble) · [FAQ](#h-faq) · [Glossary](#h-terms) · [Limitations](#h-limits)

Feature labels: **AVAILABLE**, **PRELIMINARY**, **NOT YET IMPLEMENTED**, **REQUIRES PROJECT-SPECIFIC VERIFICATION**.

<a id="h-demo"></a>

## Demo Mode and Real Project Mode
![Banner](https://github.com/speedsri/Coating-Control-Centre/blob/76bb39fcde15188a2dfe7e97ca02d53ed337863b/Coating%20Control%20Centre%20(2).png)

**AVAILABLE.** Demo Mode holds a fictitious project (DEMO-CCC-001, Example Client) that you can change freely. Its data is stored apart from real records.

1. Press `Load Demo Project`. Every value can be edited with the normal controls.
2. Choose a `Scenario`: normal conditions, climate failure, surface preparation failure, DFT warning or missing information. A scenario replaces the values on screen.
3. Change humidity, steel temperature, preparation or DFT readings and watch the Overview. Statuses read DEMO. Area labels stay while the number of reading lines is unchanged.
4. `Save this job` keeps your changes; the latest saved demo job opens next time.
5. `Restore Default Sample Values` reloads the sample after asking. `Clear Demo Data` removes all demo data and leaves the demo blank.
6. `Return to Real Project Mode` reloads with a blank real project. Nothing from the demo is carried over.

`Open in Demo Mode` sets how this browser starts. Exports are prefixed DEMO and marked "DEMONSTRATION DATA – NOT FOR PROJECT ACCEPTANCE". A demo backup cannot be restored into real mode, or the reverse. **In real mode you must still record actual site measurements.**

Even the normal scenario ends in REVIEW, not release, because DFT and scheme acceptance are unverified. Sample products are fictitious. There is no separate project date field; reports show the date they were produced.

<a id="h-quick"></a>

## Quick start

**You need:** a current desktop or mobile browser with JavaScript and storage allowed (tested only in Chromium). Internet is needed only for live weather.

1. Open `index.html` from the same place each time. Saved data belongs to that browser and address.
2. Open `Reports and records` and press `New job`.
3. Enter `Client` and `Project or asset`.
4. Work through the tabs below.
5. Press `Save this job`, then `Download full backup`.

`Help & How to Use` at the top opens this guide at the section for the current tab.

<a id="h-flow"></a>

## Project workflow

| Step | Where | Need |
|---|---|---|
| New job, project and asset details | Reports and records | Mandatory |
| Specification reference, category, durability | System designer | Mandatory for a scheme check |
| Product data | Products | Conditional: when product limits apply |
| Site climate record | Climate | Mandatory |
| Surface preparation, profile, dust, salts | Surface and rust | Mandatory |
| Coating layers | System designer | Mandatory |
| Paint quantity | Paint Quantity Calculator | Optional |
| Wet film | Wet film (WFT) | Optional |
| Dry film readings and method | Dry film (DFT) analysis | Mandatory |
| Tests, stripe coat, visual defects | Inspection and ITP | Mandatory |
| Corrective actions | Your own quality system | **NOT YET IMPLEMENTED** in the app |
| Review status, save, export | Overview, Reports and records | Mandatory |

The progress list on the Overview shows **Not started**, **In progress**, **Completed** or **Needs attention**. Completed means entries are present and pass the app's checks, not that they are approved. You may visit tabs in any order.

<a id="h-overview"></a>

## Overview

**AVAILABLE.** A summary of the checks on the data now on screen.

- **HOLD:** something failed or has not been recorded. Read each item and go to its tab.
- **REVIEW REQUIRED:** an engineer must judge the item. The banner word is REVIEW.
- **PASS:** that one recorded value met the limit used. It is not project acceptance.
- **NOT RECORDED:** there is no evidence. It is never a pass.

**RELEASE cannot be reached in this version**, because DFT and coating-scheme acceptance are not verified. `Print inspection summary` prints the summary.

<a id="h-climate"></a>

## Climate

**AVAILABLE** for recording; limits **REQUIRE PROJECT-SPECIFIC VERIFICATION**.

- **Air temperature** (°C) and **relative humidity** (%) are measured near the work.
- **Steel temperature** (°C) is measured on the steel. Paint meets the steel, not the air: cold steel can collect condensation.
- **Dew point** is the temperature at which water condenses. The app calculates it.
- **Dew-point margin** = steel temperature minus dew point.

To record a measurement:

1. Set air temperature and humidity on the sliders, and type the steel value in `Type the measured surface temperature, °C`. Set all three yourself. If a true value equals the start-up value, move away and back.
2. Enter `Instrument and calibration ref.` and `Measurement location`.
3. Press `Record site measurement`.

Changing a value afterwards makes it NOT RECORDED until you record again.

**Worked example (illustrative):** air 28 °C and humidity 70 % give a dew point of 22.0 °C. With steel at 27 °C the margin is 5.0 °C.

Generic limits are a 3 °C margin, 85 % humidity and steel 5 to 50 °C. Limits in a selected product take priority. The generic margin is not a universal ISO requirement. Follow the approved specification and TDS.

**Weather** is an online estimate, not a site measurement. The location list and labels mean:

- **Weather API location:** the place weather is fetched for. Choose it with `Quick select`, `Search`, `My location` (your device's current position) or typed `Latitude` and `Longitude`.
- **Project site:** the location saved with a job. After loading, press `Use saved project site` to fetch for it.
- **Previous location:** never applied by itself. `Use last selected location` asks you first.
- **Measurement location:** your typed description of where you measured.

`Use ground temp` applies a model value. It is not steel temperature and cannot be recorded. `Play a 24-hour day` and the condition matrix are simulations and cannot be recorded or logged. Older values can show SOURCE UNKNOWN; measure again.

<a id="h-surface"></a>

## Surface and rust

**AVAILABLE** for entry; acceptance **REQUIRES PROJECT-SPECIFIC VERIFICATION**.

- **Rust grades A to D** describe steel before cleaning, from mostly mill scale (A) to general pitting (D).
- **Sa 1, Sa 2, Sa 2½, Sa 3** are blast-cleaning grades. **St 2, St 3** are hand and power tool grades. They are different methods, so one does not satisfy a specification for the other.

Under `Preparation and cleanliness record`:

1. Select `Specified grade` and `Achieved grade`.
2. Select `Profile band µm`; enter `Measured profile min µm` and `Measured profile max µm`.
3. Enter `Dust class measured (ISO 8502-3)` and `Dust class limit`.
4. Enter `Soluble salts mg/m²` and `Salt limit mg/m²`.

Take every limit from the project specification. Drawings are guides, not inspection evidence. Profile method, instrument and photographs are **NOT YET IMPLEMENTED**.

<a id="h-design"></a>

## System designer

**AVAILABLE** for layers and calculations; scheme check **PRELIMINARY**.

1. Press `+ Add layer`. Use ▲ ▼ ✕ to move or remove.
2. Set name, colour, DFT (µm), volume solids (%) and thinner (%), or select a registered product.
3. Choose `Atmospheric category` or `Immersion category` (one only) and `Durability range`.

The cross-section draws each layer in its colour; total DFT is the sum of the layers. `Illustrative example (layers)` loads examples, not recommendations. WFT = DFT × (100 + thinner %) ÷ volume solids %. Lower volume solids need more wet film.

The scheme check compares layers and total DFT with a built-in table that has **not been verified**. Never state that a system is ISO qualified from it. CX and Im4 are not assessed.

<a id="h-pq"></a>

## Paint Quantity Calculator

**AVAILABLE.**

1. Enter `Total surface area m²`, `Application loss % (your assumption)` and `Number of coats`.
2. For each coat enter DFT and volume solids; thinner, two-pack ratio and pack size if used. Or press `Load from System Designer`.

- Theoretical litres = area × DFT ÷ (10 × volume solids %).
- Practical litres = theoretical ÷ (1 − loss fraction). It is an estimate.
- Thinner litres = practical litres × thinner %.
- Two-pack base and hardener are split by the ratio you enter.

**Worked example (illustrative):** 500 m², 100 µm, 65 % solids gives 76.9 L theoretical. With 30 % loss, practical is 109.9 L; 10 % thinner is 11.0 L.

This tab does not include the profile or pitting allowance, which belongs to the designer.

A new session starts blank. A job restores its own values. If earlier entries were never saved in a job, `Recover unassigned calculation` appears; choose one and press it to copy it into the current job, after confirming.

<a id="h-products"></a>

## Products

**AVAILABLE.** Products and brands are shared by all jobs.

1. To add your own brand, use `Add your own brand` in the designer.
2. Press `Add product`; enter `Manufacturer`, `Product name`, `Volume solids %` and limits such as `Maximum temperature °C` and `Dew point margin °C`, from the TDS.
3. Record `TDS document reference`, `TDS revision` and `TDS date`, then `Save product`. Use `Edit` to update.

`Status` is chosen by the user. `Verified from TDS` requires TDS details, a name and a date, but the app cannot check them and it is not manufacturer verification. SDS records are **NOT YET IMPLEMENTED**. `Export JSON` and `Import JSON` move product data.

<a id="h-wft"></a>

## Wet film (WFT)

**AVAILABLE.** Layers come from the designer.

1. Find the coat's row and set `Thinner %`.
2. Type readings in `WFT readings µm`, separated by spaces or commas.
3. Read `Average WFT` and `Calculated DFT`, and compare with the coat's target.

DFT = average WFT × volume solids % ÷ (100 + thinner %). This assumes thinner is a percentage by volume of paint and that volume solids are correct. It does not replace a dry film measurement. `Fill example readings` enters example data only.

<a id="h-dry"></a>

## Dry film (DFT) analysis

**PRELIMINARY. SSPC-PA 2 and ISO 19840 acceptance are NOT YET IMPLEMENTED.**

- A **gauge reading** is one probe contact. A **spot measurement** is normally the average of several close readings. An **inspection area** is a defined part of the structure with several spots. This version treats each entered value as a spot.

1. Type readings in `DFT readings µm, one per line as "value" or "point value"`, or use `Upload Bluetooth gauge CSV` or `Import CSV with header row`. `Download sample CSV format` shows the layout.
2. State units in the header, for example "DFT (mils)"; mils convert to µm. Include an area column to identify areas.
3. Enter `Specified minimum µm (required)` and `Specified maximum µm`.
4. Select `Acceptance method (project specification)`, and `PA 2 restriction level` if relevant.

With SSPC-PA 2 selected, each labelled area is screened at 80/120 % with its mean inside the limits. The level is recorded but not applied. It can fail an area but cannot pass it. Do not use it as standards acceptance. With ISO 19840 or another method, no acceptance is applied. `Generic screening check` and the charts are also screening only. `Zone filter` and `Export filtered CSV` help review.

<a id="h-itp"></a>

## Inspection and ITP

**AVAILABLE** as a record; evidence **NOT YET IMPLEMENTED**.

1. Select `Holiday test`, `Adhesion test` and `Visual examination`: Not recorded, Pass or Fail.
2. Tick each stripe item only after checking it: `Edges striped`, `Welds striped`, `Corners striped`, `Bolts striped`, `Defect-free verified`.
3. Tick any defect found. A ticked defect fails the visual check.

The `Inspection and test plan` table shows stages, criteria and results. A tick is not proof or independent approval: keep signed reports and photographs. Names, dates, corrective actions, reinspection and override are **NOT YET IMPLEMENTED**.

<a id="h-maint"></a>

## Maintenance

**PRELIMINARY.** Select the rust, blister and flaking ratings and enter `Remaining mean DFT µm`. The M1 to M4 suggestion is the app's own screening guidance, not an ISO code or an approved maintenance decision. The remaining-DFT percentage relies on the unverified scheme table.

<a id="h-qa"></a>

## QA guide

The QA guide button opens a separate file, `DT_Tanker_Coating_QA_Digital_DFT_Guide.html`. It is **not supplied** with this package; the link works only if you place it beside `index.html`.

<a id="h-save"></a>

## Saving, reports and backup

All on `Reports and records`.

- Enter `Company name`, `Reporter name`, `Client`, `Project or asset`.
- `Save this job` adds a new record; it does not overwrite older ones. Check for "Job saved."
- **Load** (in the saved list) replaces what is on screen. **Delete** is permanent.
- `New job` clears job entries but keeps company, reporter, products, brands and logs.
- `Export Excel` and `Export Word` report what is on screen. Load the right job first. The climate log sheet covers all jobs.
- `Download full backup` saves the seven data keys, including unassigned paint calculations.
- `Restore backup`, then `Confirm: replace all saved data`, replaces everything in this browser. Back up first.
- To compare two backups, open `compare-backups.html` and choose both files.

Saved jobs include inspection entries, climate record and project site. Unsaved work is lost on reload; the app warns first. Data is **not synchronised** between computers. Clearing browser data or changing browser profile can lose it. Keep backups somewhere access-controlled: they contain client and inspection information.

<a id="h-trouble"></a>

## Troubleshooting

| Problem | What to do |
|---|---|
| Cannot save, or storage is full | Read the red message. Download a full backup and free browser storage. Do not clear this site's data. |
| Saved job not listed | Check you use the same browser, profile and address. Damaged data shows a warning and is not overwritten. |
| Restore rejected | The file is not a valid seven-key backup, or a value is damaged. Keep it unedited and report it. |
| Older job has blank entries | They were never saved. Re-inspect; do not fill from memory. |
| Weather unavailable | Enter site measurements by hand. |
| CSV units wrong | Put µm or mils in the column header and import again. |
| DFT outside limits | Hold the area and follow the specification's corrective procedure. |
| Product data incomplete | Obtain the current TDS; do not guess. |
| Unsaved changes warning | Cancel, save the job, then continue. |
| Wrong project's data on screen | Check `Project or asset`; press `New job` or load the correct record before entering anything. |

<a id="h-faq"></a>

## FAQ

**Why is a good job still on HOLD or REVIEW?** Something is not recorded, or acceptance is not yet verified.

**Does changing the project name start a new job?** No. Press `New job`.

**Does it work offline?** Yes, except live weather and external links.

<a id="h-terms"></a>

## Glossary

**DFT/WFT:** dry/wet film thickness. **NDFT:** nominal DFT. **TDS/SDS:** technical/safety data sheet. **ITP:** inspection and test plan. **Volume solids:** share of paint left as dry film. **Stripe coat:** extra coat on edges, welds and similar places.

<a id="h-limits"></a>

## Limitations and disclaimer

Not yet implemented: PA 2 sampling and levels 1 to 5, ISO 19840, revisions and audit trail, user logins, approvals, photographs, defect register, override. No result here certifies compliance with any ISO, ASTM, SSPC or AMPP standard. Built-in tables, defaults and illustrations require verification against licensed standards, the project specification and manufacturer data.

This guide must be revised whenever navigation, workflow, calculations, save/load, inspection or reporting changes.
