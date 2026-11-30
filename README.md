<div align="center">

# Nifffler — Post-Migration Impact Checker

**Visual side-by-side diffing and safety verification for migrated Power BI (`.pbip`) projects — 100% local in your browser.**

<br>

[![Launch Impact Checker](https://img.shields.io/badge/▶_CLICK_TO_LAUNCH-Nifffler_Impact_Checker-1F7A5A?style=for-the-badge)](https://itstechnicallymagic.github.io/nifffler-impact-checker/)

👉 **[Open Nifffler Impact Checker in Browser →](https://itstechnicallymagic.github.io/nifffler-impact-checker/)**

</div>

---

## Try the Interactive Demo

The app opens directly in **Demo** mode so you can immediately explore every feature with **no local PBIP files required**:

* Inspect a complete **14-file sample PBIP project** covering Native SQL, Power Query M, TMDL columns, DAX measures, RLS, relationships, cultures, and PBIR report visuals/bookmarks.
* Toggle between **Original File**, **Phase 2: SQL & M Aligned**, and **Phase 3: Full Alignment** to see how diffs, KPIs, and the **What Consumer Sees** strip respond.
* Switch between **Report + Semantic Model** and **Report Only**, **Synapse → Databricks** and **Synapse → Synapse**, **Side-by-Side** and **Unified** diffs, and **Light / Dark Mode**.
* Ready to audit your own migration? Flip to **Live** in the header and select your local PBIP root folder.

---

## What is the Post-Migration Impact Checker?

The **Nifffler Post-Migration Impact Checker** is a standalone, client-side audit tool that compares your live migrated Power BI (`.pbip`) files on disk directly against the pre-migration backup archive (`Migration/Backups/*.zip`). It lets BI engineers and reviewers verify every SQL, Power Query M, TMDL, DAX, relationship, RLS, and PBIR visual change before publishing to Power BI Service.

### Key Capabilities
* **Report + Semantic Model & Report Only Toggle:**
  * **Report + Semantic Model:** Scans and diffs both `*.SemanticModel` (`.tmdl`, `diagramLayout.json`) and `*.Report` (`page.json`, `visual.json`, `bookmarks.json`, `report.json`).
  * **Report Only:** Skips `.SemanticModel` discovery and focuses strictly on thin-report `*.Report/definition/` JSON files (including `reportExtensions.json`).
* **Built-In ZIP Baseline Diffing:** Unpacks `Migration/Backups/*.zip` directly in browser memory, no manual unzipping required and renders **Side-by-Side** or **Unified** line-by-line diffs.
* **What Consumer Sees Strip & KPIs:** Summarizes at a glance whether Power Query (M) and Report View (Data Pane & Visuals) are aligned, alongside file-level change KPIs.
* **Automated Safety & Impact Checks:** Verifies unpivot row-value locks (`Record.FieldOrDefault`), relationship endpoint integrity, DAX/RLS safety, multi-column merge keys, extra target column guards (`MissingField.UseNull`), and untouched system files (`definition.pbir`, `.platform`, `.git/`).

---

## How It Works

```mermaid
flowchart LR
    A["Select PBIP Root Folder"] --> B{"Select Scope"}
    B -->|Report + Semantic Model| C["Scan SemanticModel and Report"]
    B -->|Report Only| D["Scan Report Only"]
    A --> E["Read Backup ZIP Baseline"]
    C --> F["In-Browser Line-by-Line Diff Engine"]
    D --> F
    E --> F
    F --> G["PBIP Explorer and Diff Viewer"]
    F --> H["Consumer Strip, KPIs, Safety Checks"]
```

---

## Tracked vs. Protected Files

| Category | Files Inspected |
| :--- | :--- |
| **Semantic Model** *(Report + Semantic Model mode)* | `definition/tables/*.tmdl`, `definition/roles/*.tmdl`, `definition/cultures/*.tmdl`, `expressions.tmdl`, `relationships.tmdl`, `model.tmdl`, `diagramLayout.json` |
| **Report Layer** *(Both modes)* | `definition/pages/**/page.json`, `definition/pages/**/visuals/**/visual.json`, `definition/bookmarks/*.json`, `definition/report.json`, `definition/reportExtensions.json` |
| **Protected System Files** *(Always skipped / untouched)* | `.git/`, `.gitignore`, `*.pbip`, `.pbi/*`, `StaticResources/`, `.platform`, `definition.pbir`, `definition.pbism`, `version.json`, `database.tmdl` |

---

## Requirements & Privacy

* **Browser:** Microsoft Edge or Google Chrome on desktop *(required for Live Mode via `window.showDirectoryPicker`)*.
* **Privacy:** Runs 100% locally in your browser with zero external servers or uploads.
