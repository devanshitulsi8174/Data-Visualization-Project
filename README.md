# 📊 Data Visualization Project

## Introduction

This project demonstrates how raw, unstructured data can be transformed into clear, compelling visual stories that support decision-making. Using a synthetic e-commerce sales dataset (13,000+ transactions across 2024–2025), the project walks through the full workflow of a data visualization portfolio piece: cleaning and aggregating data, choosing the right chart type for each question, and packaging everything into a polished executive dashboard.

Built with **Python, Pandas, Matplotlib, and Seaborn**, this repo is designed as a portfolio-ready example of:
- Turning raw tabular data into meaningful visuals
- Selecting the right chart type for the right insight (trend → line, comparison → bar, composition → pie/donut, correlation → heatmap, distribution → histogram)
- Designing for clarity: consistent color palettes, labeled axes, formatted currency, and readable typography
- Assembling individual charts into a single multi-panel dashboard for at-a-glance decision-making

## 🖼️ Live Demo / Screenshots

### Executive Dashboard
![Executive Dashboard](images/06_executive_dashboard.png)

### Monthly Revenue Trend
![Monthly Revenue Trend](images/01_monthly_revenue_trend.png)

### Revenue by Category
![Revenue by Category](images/02_revenue_by_category.png)

### Sales Channel Mix
![Channel Mix](images/03_channel_mix_donut.png)

### Region vs Category Heatmap
![Heatmap](images/04_region_category_heatmap.png)

### Customer Ratings Distribution
![Ratings Distribution](images/05_ratings_distribution.png)

## 🔍 Key Insights

- Revenue peaks sharply in **November–December**, driven by seasonal holiday demand.
- **Electronics** and **Apparel** are the top two revenue-generating categories.
- **Online** is the dominant sales channel, followed by Marketplace and In-Store.
- Revenue is fairly evenly distributed across regions, with slight concentration in specific region–category combinations (see heatmap).
- Customer ratings skew positive, clustering around 4.0–4.5, indicating healthy customer satisfaction.

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data cleaning & aggregation |
| Matplotlib | Chart rendering engine |
| Seaborn | Statistical visualization & styling |
| NumPy | Synthetic data generation |

## 📁 Project Structure

```
Data-Visualization-Project/
│
├── data/
│   ├── generate_data.py     # Generates the synthetic sales dataset
│   └── sales_data.csv       # 13,000+ row dataset used in the analysis
│
├── images/                  # All generated chart screenshots
│   ├── 01_monthly_revenue_trend.png
│   ├── 02_revenue_by_category.png
│   ├── 03_channel_mix_donut.png
│   ├── 04_region_category_heatmap.png
│   ├── 05_ratings_distribution.png
│   └── 06_executive_dashboard.png
│
├── visualize.py              # Main script: generates all charts
├── requirements.txt
└── README.md
```

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/devanshitulsi8174/Data-Visualization-Project.git
cd Data-Visualization-Project

# 2. Install dependencies
pip install -r requirements.txt

# 3. Generate the dataset (optional — sales_data.csv is already included)
python data/generate_data.py

# 4. Generate all charts
python visualize.py
```

All charts will be saved to the `/images` folder.

## 📌 Future Improvements

- Add an interactive Tableau/Plotly dashboard version
- Add time-series forecasting for revenue prediction
- Deploy an interactive Streamlit app for live filtering by region/category/channel

## 👤 Author

**Devanshi Tulsi**
Portfolio project for data visualization & analytics skills.

---
⭐ If you find this project useful, consider giving it a star!
