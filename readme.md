<div align="center">

# 🛵 Bangalore Rapido Analysis

### *Decoding Bangalore's Ride-Hailing Patterns with Data*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 🚀 Project Overview

This project is a **full-cycle exploratory data analysis (EDA)** of Rapido ride data from **Bangalore, India**. From raw CSV ingestion all the way to visual storytelling, the notebook uncovers hidden patterns in urban mobility — ride preferences, fare structures, payment behaviours, and route trends.

> 💡 **TL;DR** — Bangalore riders overwhelmingly prefer bikes & autos for mid-to-long range commutes (~25 km), enjoy a ~90% ride completion rate, and pay mostly through Paytm — with surprisingly flat fares across vehicle types.

---

## 📁 Project Structure

```
Bang_rapido_analys/
│
├── 📓 Bang_rapido_analys.ipynb   # Main analysis notebook
├── 📄 rides_data.csv             # Raw dataset (ride records)
└── 📋 README.md                  # You are here!
```

---

## 🔍 What's Inside the Notebook?

The analysis follows a clean, end-to-end pipeline:

### 🧱 1. Environment Setup & Data Loading
- Library imports: `NumPy`, `Pandas`, `Matplotlib`, `Seaborn`
- Loading `rides_data.csv` into a DataFrame

### 🔎 2. Initial Data Inspection
- Previewing first & last rows
- Checking shape (rows × columns)
- Reviewing data types and non-null counts
- Statistical summary via `.describe()`
- Fixing date/time column types

### 🧹 3. Data Cleaning
| Task | Approach |
|------|----------|
| Missing numeric values | Filled with **column mean** |
| Missing categorical values | Filled with **mode** |
| Duplicate rows | Detected and reported |
| Extreme outliers | Removed rows with zero/negative `duration`, `distance`, `fare` |

### 📊 4. Exploratory Data Analysis

**Univariate Analysis**
- Distribution of `services` (Bike, Auto, Cab)
- Breakdown of `ride_status` (Completed, Cancelled, etc.)
- Payment method frequency

**Bivariate Analysis**
- Average fare & ride count by service type
- Total revenue by payment method
- Rides count by status
- Average distance between source-destination pairs
- Daily ride volume trends
- Hotspot pickup locations by date

**Correlation Check**
- Correlation matrix on all numeric features

### 📈 5. Visualizations

| Chart | Insight |
|-------|---------|
| 📉 Histogram (KDE) | Fare distribution segmented by service type |
| 🥧 Pie Chart | Market share of each Rapido service |
| 🌡️ Heatmap | Correlation between numeric variables |

---

## 💡 Key Findings

```
🏍️  Primary vehicle type → Bike & Auto for mid-long commutes (~25 km avg)
✅  Ride completion rate  → ~90% (highly reliable service)
💰  Fare behaviour        → Surprisingly flat across vehicle categories
📱  Top payment method    → Paytm dominates transactions
📍  City                  → Bangalore (Bengaluru), Karnataka, India
```

---

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, aggregation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `Jupyter Notebook` | Interactive analysis environment |

---

## ⚡ Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/your-username/bang-rapido-analysis.git
cd bang-rapido-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook Bang_rapido_analys.ipynb
```

> ⚠️ Make sure `rides_data.csv` is in the same directory as the notebook before running.

---

## 📌 Dataset Columns (Expected)

| Column | Description |
|--------|-------------|
| `ride_id` | Unique identifier for each ride |
| `date` | Date of the ride |
| `time` | Timestamp of the ride |
| `source` | Pickup location |
| `destination` | Drop-off location |
| `services` | Vehicle type (Bike / Auto / Cab) |
| `distance` | Distance covered (km) |
| `duration` | Ride duration |
| `ride_charge` | Base fare |
| `misc_charge` | Additional charges |
| `total_fare` | Total amount paid |
| `payment_method` | Mode of payment |
| `ride_status` | Completed / Cancelled / etc. |

---

<div align="center">

**Made with 🧠 + ☕ | Powered by Python & Open Data**

*If this project helped you, consider ⭐ starring the repo!*

</div>