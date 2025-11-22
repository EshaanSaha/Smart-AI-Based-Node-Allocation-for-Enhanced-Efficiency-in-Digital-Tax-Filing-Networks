# Smart-AI-Based-Node-Allocation-for-Enhanced-Efficiency-in-Digital-Tax-Filing-Networks
# Tax Filing Workload Dataset

## Overview
This repository contains the dataset used in the research paper:

**“Smart AI-Based Node Allocation for Enhanced Efficiency in Digital Tax Filing Networks”**

The dataset represents hour-wise workload patterns, request distributions, and predicted traffic values used for evaluating system performance in the study.

---

## Dataset Description

**File:** `tax_filing_workload_dataset.csv`  
**Total Records:** 720 (30 days × 24 hours)

### Columns
| Column | Description |
|--------|-------------|
| `hour` | Hour index in the evaluation period (0–719) |
| `total_users` | Number of filing requests in that hour |
| `simple_req` | Number of simple filing requests |
| `complex_req` | Number of complex filing requests |
| `predicted_load` | Hour-ahead predicted request volume (ARIMA–LSTM model, ~8.4% MAPE) |
