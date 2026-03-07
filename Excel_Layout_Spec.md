# Target Excel Layout (Proposed)

This document provides a concrete sample layout and recommended structure for organizing Subject Matter, headers, and document rows in Excel.

## 1) Sample of the target Excel layout

### Option A (recommended): dedicated columns

| File Name | Location | Subject Matter | Header | Subheader | Document Title | Notes |
|---|---|---|---|---|---|---|
| asbestos_case_001.pdf | /references/cases/ | Case Law | Federal Decisions | 2nd Circuit | Smith v. XYZ Corp. (1988) | Landmark liability ruling |
| asbestos_case_002.pdf | /references/cases/ | Case Law | Federal Decisions | 9th Circuit | Jones v. ACME Insulation (1991) | Causation analysis |
| osha_guide_1972.pdf | /references/regulations/ | Regulations | Workplace Safety | OSHA | Occupational Exposure Standard (1972) | Initial exposure limits |

### Option B: grouped rows (visual hierarchy)

| File Name | Location | Header | Subheader | Document Title | Notes |
|---|---|---|---|---|---|
| **[Subject Matter] Case Law** |  |  |  |  |  |
|  |  | **[Header] Federal Decisions** |  |  |  |
| asbestos_case_001.pdf | /references/cases/ |  | 2nd Circuit | Smith v. XYZ Corp. (1988) | Landmark liability ruling |
| asbestos_case_002.pdf | /references/cases/ |  | 9th Circuit | Jones v. ACME Insulation (1991) | Causation analysis |

## 2) Header model confirmation

Use **dedicated columns** for `Subject Matter`, `Header`, and `Subheader`.

Reason: this format is easier to sort/filter/pivot, easier to validate, and less fragile than merged-cell row headers.

## 3) Exact column order and formatting constraints

Recommended fixed order:

1. `File Name` (**must be first**)
2. `Location` (**must be second**)
3. `Subject Matter`
4. `Header`
5. `Subheader`
6. `Document Title`
7. `Notes`

Formatting constraints:

- Header row: bold.
- Freeze top row.
- No merged cells in data rows.
- Keep one document per row.
- Optional data validation lists for `Subject Matter`, `Header`, and `Subheader`.

## 4) Grouping behavior confirmation

If visual grouping is required for presentation, each `Subject Matter` can appear as a top-level grouping row with headers beneath it and document rows under each header.

However, for data integrity and automation, keep the canonical workbook in the **dedicated-column model** (Option A), and generate grouped views as needed.
