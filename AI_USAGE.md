# AI_USAGE.md

## AI Assistance Log — DataWrangler Pro

This document records all AI assistance used during development, as required by the coursework specification.

---

## Tools Used

- **Claude (Anthropic)** — primary development assistant
- **GitHub Copilot** — inline code suggestions (optional)

---

## What Was AI-Generated

### App Architecture & Structure
- Overall multi-page Streamlit layout with `st.session_state` session management
- Navigation routing pattern between pages
- CSS theming (dark mode, Space Mono font, cyan accent palette)

### Page A — Upload & Overview
- File loader with caching (`@st.cache_data`)
- Profiling function (`profile_dataset`)
- Missingness bar chart and heatmap

### Page B — Cleaning & Prep Studio
- All 8 cleaning categories and their UI controls
- Transformation log data structure
- Before/after comparison helper
- `log_step` function

### Page C — Visualization Builder
- All 6 chart rendering functions (histogram, boxplot, scatter, line, bar, heatmap)
- Filter panel logic
- Matplotlib dark-mode styling

### Page D — Export & Report
- CSV and Excel export logic
- Human-readable text report builder
- JSON recipe serialization
- Python script snippet generator

### Sample Data Generation Scripts
- `ecommerce_sales.csv` and `hr_employee_data.csv` generation scripts

---

## What Was Verified Manually

| Feature | Manual Verification |
|---------|---------------------|
| Missing value fills | Tested each method (mean, median, mode, ffill, bfill, constant) on sample data |
| Duplicate detection/removal | Verified row counts before/after with known duplicate dataset |
| Type conversion (dirty numeric) | Manually tested with strings like "$1,234.56" and "€99" |
| Outlier detection | Cross-checked IQR bounds against manual calculation |
| Min-max scaling | Verified output range [0,1] after applying |
| Z-score standardization | Verified mean ≈ 0, std ≈ 1 after applying |
| One-hot encoding | Checked new column count matches unique category count |
| Formula-based column creation | Tested `log(unit_price + 1)`, `quantity * unit_price` manually |
| Binning | Verified bin labels and boundaries |
| Validation rules | Confirmed violation counts match manual filter |
| Export (CSV) | Downloaded and opened in Excel to verify structure |
| Export (JSON recipe) | Validated JSON structure |
| Transformation log | Verified all steps are recorded and displayed correctly |
| Undo functionality | Confirmed undo removes the last step from the log |
| Reset session | Confirmed all state is cleared |
| Error handling | Tested with invalid file types, empty column selections, bad formulas |

---

## Prompts Used (Summary)

> Note: Full prompt-by-prompt conversation logs should be attached separately per the submission requirement ("All chat and prompts used from A to Z for the dev").

**Key prompts included:**
1. Initial architecture prompt: "Build a Streamlit data preparation studio with 4 pages..."
2. Cleaning Studio prompt: "Implement all 8 cleaning categories with before/after previews..."
3. Visualization Builder: "Create 6 chart types with dark-mode matplotlib styling..."
4. Export/Report: "Generate a human-readable report + JSON recipe + Python script..."
5. Sample data generation: "Create two realistic CSV datasets with missings, outliers, duplicates..."
6. CSS theming: "Dark mode Streamlit with Space Mono font and cyan accents..."

---

## Notes on AI Limitations Observed

- AI-generated formula evaluation (`eval()`) was simplified and sandboxed manually to prevent code injection.
- Some chart edge cases (empty dataframes after heavy filtering) required manual error handling additions.
- Excel export with openpyxl needed manual testing to ensure dual-sheet structure worked correctly.
- The undo mechanism was simplified from a full-replay model to a "reset + log preservation" model for reliability.
