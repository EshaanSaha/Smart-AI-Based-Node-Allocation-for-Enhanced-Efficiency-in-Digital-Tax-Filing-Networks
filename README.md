# Smart AI-Based Node Allocation for Digital Tax Filing Networks

This repository publishes the workload dataset associated with the research study **“Smart AI-Based Node Allocation for Enhanced Efficiency in Digital Tax Filing Networks.”**

It is a **research dataset repository**, not a complete deployment of the node-allocation system. The dataset captures hourly request patterns and predicted workload values intended for analysis of resource allocation under changing demand.

## Dataset at a glance

| Property | Value |
|---|---|
| File | `tax_filing_workload_dataset.csv` |
| Records | 720 |
| Coverage represented | 30 days × 24 hourly intervals |
| Granularity | Hourly |
| Use case | Workload analysis and node-allocation research |

## Data dictionary

| Column | Description |
|---|---|
| `hour` | Hour index in the evaluation period (0–719) |
| `total_users` | Total filing requests represented in the hour |
| `simple_req` | Number of simple filing requests |
| `complex_req` | Number of complex filing requests |
| `predicted_load` | Hour-ahead predicted request volume associated with the study's ARIMA–LSTM forecasting workflow |

The original project notes report approximately **8.4% MAPE** for the workload forecast. The model training and evaluation pipeline is not included in this dataset-only repository, so the reported figure cannot be reproduced from this CSV alone.

## Load and inspect the data

```python
import pandas as pd

data = pd.read_csv("tax_filing_workload_dataset.csv")

print(data.shape)
print(data.head())
print(data.describe())
```

Example hourly workload comparison:

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(12, 4))
plt.plot(data["hour"], data["total_users"], label="Observed workload")
plt.plot(data["hour"], data["predicted_load"], label="Predicted load")
plt.xlabel("Hour in evaluation period")
plt.ylabel("Requests")
plt.title("Hourly tax-filing workload")
plt.legend()
plt.tight_layout()
plt.show()
```

## Potential research uses

- Inspect daily and hourly workload patterns.
- Compare observed and forecast request volumes.
- Separate simple and complex request demand.
- Explore node-capacity planning and load-balancing strategies.
- Use as a starting point for reproducible scheduling and allocation experiments.

## Reproducibility notes

- The dataset contains a finite 30-day workload trace; it should not be interpreted as a live production traffic feed.
- The CSV alone does not include the forecasting or node-allocation source code.
- Document any assumptions about capacity, service time, node heterogeneity and scheduling policy when using the data for new experiments.

---

**Research area:** AI-assisted workload forecasting · Resource allocation · Distributed systems
