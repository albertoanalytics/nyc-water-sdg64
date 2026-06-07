# NYC Water Consumption — Machine Learning for SDG 6.4

## What This Is

A proof-of-concept demonstrating how machine learning can support monitoring and projection of [UN Sustainable Development Goal 6.4](https://sdgs.un.org/goals/goal6) — **Water-Use Efficiency** — using New York City's historical water consumption data as a case study.

The project is intentionally scoped as a **first iteration**. It is designed to show what ML can contribute to a real-world SDG challenge, not to serve as a production-grade forecast. The methodology here is a starting point that a full ML engineering team could build on.

---

## The SDG 6.4 Connection

SDG Target 6.4 calls for substantial increases in water-use efficiency across all sectors by 2030. A core metric is **per capita consumption** — how many gallons each person uses per day. Tracking this figure over time reveals whether a city is becoming more water-efficient independent of population growth.

NYC's data tells a compelling story: per-capita consumption declined from a peak of over 200 gallons/person/day in the late 1970s to approximately 118 gallons/person/day in 2024 — roughly a **40% reduction**. This project applies ML to quantify that trend and estimate where it is heading.

The right chart below illustrates why per-capita is the right metric: even as NYC's population grew, total consumption fell — a textbook example of demand-side efficiency gains.

---

## What the Pipeline Does

| Step | Description |
|---|---|
| **Data Ingestion** | Fetches live data from the NYC Open Data API on each run — no static file |
| **EDA** | Visualises the per-capita efficiency trend and the decoupling of consumption from population growth |
| **Modelling** | Trains Random Forest and Polynomial Regression on the historical trend |
| **Evaluation** | Compares models on a chronological hold-out period (2014–2024) using RMSE and R² |
| **Estimation** | Produces a 2025 per-capita consumption estimate as a practical demonstration endpoint |

---

## Key Finding

NYC has reduced per-capita water consumption by approximately **40% from its historical peak**, and the trend has plateaued near 118 gallons/person/day since ~2013 — consistent with conservation maturity rather than continued decline.

The Random Forest model captures this plateau behaviour and produces a 2025 estimate close to recent observed values. Exact metrics are computed dynamically on each run from the live dataset.

---

## How to Run

**Requirements:** Python 3.8+, `pandas`, `numpy`, `matplotlib`, `scikit-learn`

```bash
git clone https://github.com/<your-username>/nyc-water-sdg64.git
cd nyc-water-sdg64
pip install pandas numpy matplotlib scikit-learn
jupyter notebook NYC_Water_SDG64_Forecast_v4.ipynb
```

An internet connection is required — data is fetched live from the NYC Open Data API on each run.

---

## Honest Limitations

This is a first-iteration exercise. The following would be required before results could inform real planning decisions:

- **Cross-validation** across multiple time windows, not a single split
- **Confidence intervals** around the estimate
- **GDP integration** — SDG 6.4 formally measures efficiency as consumption per unit of economic output, not just per capita; incorporating NYC GDP data would tighten the alignment
- **Baseline comparison** — does the ML model meaningfully outperform simply using last year's value?
- **Hyperparameter tuning** — both models use default settings

---

## Where This Could Go Next

This pipeline is a foundation. With ML engineering resources, the natural next steps are:

- Extend to other cities or countries for cross-sectional SDG benchmarking
- Apply the same framework to other SDGs where time-series ML adds value (energy efficiency, air quality, urban heat)
- Integrate GDP data to compute the formal SDG 6.4 water-use efficiency ratio
- Build a monitoring dashboard that updates automatically as new data is published

---

## References

- City of New York. (2026). *NYC Open Data: Water Consumption and Population Data.* https://data.cityofnewyork.us/Environment/Water-Consumption-in-the-City-of-New-York/ia2d-e54m
- United Nations. (2015). *Transforming our world: the 2030 Agenda for Sustainable Development* — SDG 6.4. https://sdgs.un.org/goals/goal6
- UN-Water. (2025). *The UN World Water Development Report: Urban Water Security.*
- U.S. Census Bureau. (2025). *New York City Population Estimate, July 2025.*

---

## License

MIT License. See `LICENSE` for details.
