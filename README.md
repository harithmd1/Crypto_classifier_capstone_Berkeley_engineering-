

# 📘 CryptoClassifier – Clustering Cryptocurrency Behavior

### Using PCA + K-Means + Interactive Plotly Visualization

## 📌 Overview

The goal of this project is to analyze and cluster cryptocurrency behavior using unsupervised machine learning techniques. By extracting statistical patterns from daily price and volume data, this model groups cryptocurrencies based on similarities in volatility, returns, and trend structure.

This helps answer questions such as:
**“Which cryptocurrencies behave similarly?”**
**“Are there clusters of high-volatility coins vs. stable assets?”**
**“Which tokens exhibit similar statistical signatures?”**

The full project provides:

* Data ingestion + cleaning
* Feature engineering
* Dimensionality reduction (PCA)
* Clustering (K-Means with elbow & silhouette selection)
* Interactive 2D & 3D Plotly visualizations
* Cluster-level summary & descriptive interpretation

---

## 📂 Dataset

The project expects a CSV file containing at least:

| Column                    | Description                                 |
| ------------------------- | ------------------------------------------- |
| `date`                    | Daily timestamp                             |
| `symbol`                  | Cryptocurrency symbol (BTC, ETH, BNB, etc.) |
| `close`                   | Closing price                               |
| `volume`                  | Trading volume                              |
| `market_cap` *(optional)* | Market capitalization                       |

Each symbol contains multiple dates; the pipeline reduces each token into a single aggregated feature vector.

---

## 🧠 Methodology

### 1. **Data Preprocessing**

* Convert dates
* Sort by symbol/date
* Remove zeros/invalid rows
* Compute percent returns
* Compute 7-day and 30-day rolling volatility
* Compute moving-average ratios
* Aggregate per-coin summary statistics:

  * Mean return
  * Volatility (short vs long window)
  * Average volume
  * Market cap (if available)

Each crypto becomes one row with engineered features.

---

### 2. **Feature Scaling**

`StandardScaler()` is used so all features contribute equally.

---

### 3. **Dimensionality Reduction (PCA)**

* Reduce to 3 principal components
* Capture majority of variance
* Enable visual clustering

---

### 4. **Clustering (K-Means)**

Two model selection techniques are used:

| Method                   | Purpose                                         |
| ------------------------ | ----------------------------------------------- |
| **Elbow plot (inertia)** | Shows diminishing returns in cluster separation |
| **Silhouette score**     | Quantifies cluster validity                     |

Whichever `k` maximizes silhouette score is selected as the optimal number of clusters.

---

### 5. **Visualization**

The project outputs:

#### ✔ Static Matplotlib Plots

* PCA 2D cluster scatter

#### ✔ Interactive Plotly Plots

* 2D interactive PCA plot
* 3D rotating PCA scatter
* Hover labels for each cryptocurrency

These allow intuitive exploration of the clusters.

---

## 🔬 Results & Insights

Although actual numerical cluster assignments depend on your dataset, this study typically reveals:

---

### **Cluster 1 – High Volatility Coins**

* Large average return fluctuations
* High rolling volatility
* Often small-cap or speculative coins
* Rapid price pumps/dumps

---

### **Cluster 2 – Mid-Range, Trend-Following Coins**

* Moderate volatility
* Clear moving-average structure
* Higher trading volume
* Includes well-established altcoins

---

### **Cluster 3 – Stable or Large-Cap Coins**

* Lower volatility
* High market cap
* Smoother price action
* Often includes BTC, ETH, BNB

---

These clusters help investors, analysts, or researchers categorize assets by behavior—not by market narratives.

---

## ▶ How to Run the Code

### 1. Install dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn plotly
```

---

### 2. Place your dataset file in the same directory

Example:

```
crypto_data.csv
cryptoclassifier_full.py
README.md
```

---

### 3. Run the pipeline script

```bash
python cryptoclassifier_full.py
```

---

### 4. Outputs Generated

* Elbow plot (matplotlib)
* Silhouette plot (matplotlib)
* PCA 2D cluster map
* Plotly Interactive 2D & 3D cluster visualizations
* Cluster summary statistics printed to console

---

## 🚀 Next Steps

### 🔧 Improvements

* Replace K-Means with **HDBSCAN** for non-spherical cluster shapes
* Apply **time-dependent models** (LSTM, Transformers)
* Analyze additional market indicators such as:

  * On-chain data
  * Sentiment indexes
  * Funding rates

### 📈 Deployment Possibilities

* Real-time clustering dashboard
* Auto-labeling new cryptocurrencies based on feature similarity
* Portfolio diversification tools based on cluster separation

---

## 👤 Author

*HARITH ALSHUWAYK
