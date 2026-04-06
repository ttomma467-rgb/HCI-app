# ⚗️ DataWrangler Pro

**AI-Assisted Data Wrangler & Visualizer** — HCI Coursework 2025–26

A Streamlit application that acts as a mini "data preparation studio". Upload any dataset and interactively clean, transform, and visualize it — all without writing a single line of code.

---

## 🚀 Quick Start

```bash
pip install -r requirements.txt
streamlit run app.py
```

Then open [http://localhost:8501](http://localhost:8501) in your browser.

---

## 📁 Project Structure

```
data_wrangler/
├── app.py                        # Main entry point (navigation + CSS)
├── requirements.txt
├── README.md
├── AI_USAGE.md
├── sample_data/
│   ├── ecommerce_sales.csv       # 1,230 rows × 13 cols (mixed types + missings + outliers)
│   └── hr_employee_data.csv      # 1,125 rows × 14 cols (mixed types + missings + outliers)
└── pages/
    ├── page_a_upload.py          # Page A: Upload & Overview
    ├── page_b_cleaning.py        # Page B: Cleaning & Prep Studio
    ├── page_c_viz.py             # Page C: Visualization Builder
    └── page_d_export.py          # Page D: Export & Report
```

---

## 📄 Pages

### Page A — Upload & Overview
- Upload CSV, Excel (.xlsx), or JSON files
- Or load a built-in sample dataset
- Displays: shape, column types, summary stats, missing values, duplicates
- Missingness bar chart + heatmap
- Reset session button

### Page B — Cleaning & Prep Studio
All operations apply to a **working copy** — the original is always preserved.

| Tab | Features |
|-----|----------|
| Missing Values | Drop rows/cols, fill with constant/mean/median/mode/ffill/bfill, before/after preview |
| Duplicates | Full-row + subset detection, remove (keep first/last/none), view groups |
| Data Types | Convert to numeric/integer/string/datetime/boolean, dirty-numeric cleaning |
| Categorical | Trim/case, value mapping (UI table), rare grouping, one-hot encoding |
| Numeric | IQR/Z-score outlier detection, cap/winsorize/remove, histogram + boxplot |
| Normalization | Min-max, Z-score, Robust, Log transform; before/after stats |
| Column Ops | Rename, drop, create derived columns (formula), binning (equal-width/quantile) |
| Validation | Range checks, allowed categories, non-null; violations table + export |
| Log | Full transformation log with undo last / reset all |

### Page C — Visualization Builder
- 6 chart types: Histogram, Box Plot, Scatter, Line (time series), Bar (grouped), Heatmap/Correlation
- Categorical + numeric filters
- Color/group-by column
- Aggregation (mean/sum/count/median)
- Top-N for bar charts
- Download chart as PNG

### Page D — Export & Report
- Export cleaned dataset as CSV or Excel (with original data on second sheet)
- Human-readable transformation report (.txt)
- JSON pipeline recipe (machine-readable, reproducible)
- Auto-generated Python/pandas script snippet

---

## 🧪 Sample Datasets

| Dataset | Rows | Cols | Features |
|---------|------|------|----------|
| `ecommerce_sales.csv` | 1,230 | 13 | Mixed types, 7% missing per col, 30 duplicates, price outliers, inconsistent casing |
| `hr_employee_data.csv` | 1,125 | 14 | Mixed types, 6% missing per col, 25 duplicates, salary outliers, inconsistent education labels |

---

## ⚙️ Engineering Notes

- **Working copy architecture**: `st.session_state.working_df` is always distinct from `st.session_state.original_df`
- **Caching**: `@st.cache_data` on file loaders to avoid re-reading on every interaction
- **Transformation log**: every step is recorded with operation name, parameters, affected columns, and timestamp
- **Undo**: removes last log entry and resets working copy to original (stateless replay model)
- **Error handling**: all transformation blocks are wrapped in try/except with user-friendly messages
- **Validation**: column-type guards (e.g., scaling only applies to numeric columns)

---

## 📦 Deliverables Checklist

- [x] app.py + pages/
- [x] requirements.txt
- [x] README.md
- [x] sample_data/ (2 datasets ≥ 1,000 rows, ≥ 8 cols, mixed types, missings)
- [ ] Demo video (3–5 min) — record separately
- [ ] Transformation report example — generated at runtime via Page D
- [x] AI_USAGE.md
- [ ] Deployed Streamlit URL — deploy via share.streamlit.io
- [ ] 2-page team reflection (write manually, no AI)
