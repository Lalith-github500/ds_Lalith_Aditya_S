# ds_<Lalith Aditya S> - Data Science Assignment Submission

## Overview
This repository contains my submission for the **Web3 Trading Team Data Science Assignment**.  
The analysis explores the relationship between market sentiment (**Fear & Greed Index**) and trading behavior on **Hyperliquid (2023–2025 trades)**, identifying **contrarian alpha in fear regimes** and **efficiency signals in extreme greed**.

**Key outputs:**
- Merged daily dataset (479 observations)
- EDA visuals
- Causality tests (VAR/Granger)
- Refined strategy yielding **+7.2% simulated PnL edge** ($10.98M vs. $10.25M baseline)

All work performed in **Google Colab** for reproducibility.  
**Total runtime:** ~5 minutes.

---

## 📁 Folder Structure

```
ds_<Lalith Aditya S>/
├── notebook_1.ipynb          # Core: Data loading, EDA, causality, initial strategy
├── notebook_2.ipynb          # (Optional) Advanced: Clustering (KMeans), ML prediction (RF)
├── csv_files/                # Processed data
│   ├── processed_daily_merged.csv    # Daily aggregates + sentiment merge (479 rows)
│   └── pnl_per_volume_summary.csv    # Summary stats by classification
├── outputs/                  # Visuals
│   ├── eda_visuals.png       # Boxplots, heatmap, time series
│   ├── pnl_per_volume_bar.png # Bar chart of % returns
│   └── strategy_comparison_bar.png  # Baseline vs. strategy PnL
│   └── clusters_per_sentiment.png  # Daily trade clusters by sentiment
├── ds_report.pdf             # Summarized insights & recommendations
└── README.md                 # This file
```

---


---

## Setup & Run Instructions

### **Clone Repository**
```bash
git clone https://github.com/Lalith-github500/ds_Lalith-Aditya-S.git
cd ds_Lalith-Aditya-S

```

### **Google Colab (Recommended)**
1. Open `https://drive.google.com/file/d/1xvYYfcicsn-hbyMoJsXAb3n8nKJGdzF3/view?usp=drive_link` (public: Anyone with link can view).  
2. Mount Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Upload raw CSVs (`fear_greed_index.csv`, `historical_data.csv`) to `/content/drive/MyDrive/`.
4. Run cells sequentially — outputs auto-save to `csv_files/` and `outputs/`.

### **Local Environment (Alternative)**
```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy scikit-learn reportlab
```
- Place raw CSVs in the project root.
- Run Jupyter Notebook: `jupyter notebook notebook_1.ipynb`.

---

## 🧠 Dependencies

- **Python:** 3.10+
- **Core:** pandas, numpy, matplotlib, seaborn, scipy, statsmodels  
- **Advanced:** scikit-learn (for notebook_2)  
- **PDF:** reportlab (for ds_report.pdf)  
*(All pre-installed in Google Colab)*

---

## 📊 Key Notes

- **Data Handling:** Full datasets processed (211k trades, 2.6k sentiment days); overlaps 2023–2025.  
  Sentiment mapped numerically *(Extreme Fear = 0, etc.)*.
- **Insights Highlight:** Contrarian signal — Fear drives 41% PnL on 22% days (**t-test p = 0.002**).  
  Strategy refines exposure by % returns.
- **Limitations:** Closed PnL only; proxy risk via volume_std (no leverage data).
- **Compliance:** Structure mirrors instructions; Colab links public; GitHub updated identically.

---

## 📬 Contact

**Candidate:** <Lalith Aditya S>  
**Email:** iamlalithwork@gmail.com  
**LinkedIn:** <https://www.linkedin.com/in/lalith-aditya-s-7165212a2/>  
**GitHub:** <https://github.com/Lalith-github500>

> Questions? Reply to the application. Thanks for reviewing!
