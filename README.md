# Adidas Sales Forecasting — Time Series Analysis

Time series analysis and sales forecasting on **Adidas quarterly revenue data (2000–2022)** using SARIMAX statistical modeling.

## Results

- **Model:** SARIMAX(1, 0, 0)
- **Observations:** 88 quarterly data points (Q1 2000 → Q4 2021)
- **Forecast:** 8 quarters ahead (2 years)
- **AIC:** 1375.88

## Project Structure

```
adidas-sales-time-series/
├── Adidas Sales Prediction Time Series.ipynb
├── adidas-quarterly-sales.csv          # Quarterly revenue data (USD millions)
└── requirements.txt
```

## Notebook Contents

1. **Data Loading & Visualization** — Plotly interactive line chart
2. **Seasonal Decomposition** — Trend, seasonal, residual breakdown
3. **Autocorrelation Analysis** — ACF plot to identify AR order
4. **SARIMAX Modeling** — Model fitting and summary statistics
5. **Forecasting** — 8-quarter ahead predictions plotted against historical data

## Dataset

- **Source:** Adidas quarterly sales reports
- **Period:** Q1 2000 — Q4 2021
- **Unit:** Revenue in USD millions

## Installation

```bash
pip install -r requirements.txt
jupyter notebook "Adidas Sales Prediction Time Series.ipynb"
```

## Tech Stack

- Python 3.x
- pandas
- statsmodels (SARIMAX)
- plotly
- matplotlib

---

## Türkçe Açıklama

### Adidas Satış Tahmini — Zaman Serisi Analizi

Adidas'ın **2000–2022 yılları arası çeyreklik satış verisi** üzerinde SARIMAX istatistiksel modeli kullanılarak satış tahmini yapılan bir proje.

### Sonuçlar

- **Model:** SARIMAX(1, 0, 0)
- **Gözlem Sayısı:** 88 çeyreklik veri (Q1 2000 – Q4 2021)
- **Tahmin:** 8 çeyrek ileriye (2 yıl)
- **AIC Skoru:** 1375.88

### Notebook İçeriği

1. **Veri Yükleme & Görselleştirme** — Plotly interaktif çizgi grafiği
2. **Mevsimsel Ayrıştırma** — Trend, mevsimsellik, artık bileşenleri
3. **Otokorelasyon Analizi** — AR mertebesini belirlemek için ACF grafiği
4. **SARIMAX Modeli** — Model uydurma ve özet istatistikler
5. **Tahmin** — Geçmiş verilerle karşılaştırmalı tahmin grafiği

### Kurulum

```bash
pip install -r requirements.txt
jupyter notebook "Adidas Sales Prediction Time Series.ipynb"
```

## Lisans

MIT License — Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
