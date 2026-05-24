# Mobile Network Traffic Forecasting

Comparative time series analysis and forecasting of mobile internet traffic using the Telecom Italia Mobile (TIM) dataset for the city of Milan. This project implements and evaluates three forecasting models — SARIMA, LSTM, and Transformer — on real-world mobile network data.

---

## Dataset

The dataset was released by Telecom Italia Mobile (TIM) as part of a data analysis challenge and is publicly available on the Harvard Dataverse.

| Dataset | Description | Link |
|---------|-------------|------|
| Telecommunications Activity (Milan) | Mobile network traffic records | [DOI: 10.7910/DVN/EGZHFV](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV) |
| Milan Grid | Geographic tessellation (GeoJSON) | [DOI: 10.7910/DVN/QJWLFU](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/QJWLFU) |

The telecommunications dataset consists of 62 daily `.txt` files (approximately 19 GB uncompressed) covering the period November 1, 2013 to January 1, 2014. Each record contains a square ID, Unix millisecond timestamp, and internet activity value for one of 10,000 geographic grid areas.

> **Note:** Due to memory constraints, only the files covering November 1–14 and December 1–22 are required to run the full pipeline. This covers all EDA and forecasting requirements of the assignment.

---

## Demo Video

A full walkthrough of the implementation, results, and design decisions is available here:

[Watch on YouTube](https://youtu.be/UEOY2FkDP5Y)

---

## Project Structure

```
mobile-network-traffic-forecasting/
│
├── mobile_traffic_analysis.ipynb   # Main notebook (all three tasks)
└── README.md                       # This file
```

All figures and processed data are saved to Google Drive during execution.

---

## Requirements

### Hardware
- Google Colab (recommended) with at least 12 GB RAM
- GPU runtime recommended for LSTM and Transformer training (T4 or equivalent)
- At least 8 GB of free Google Drive storage

### Software
All dependencies are installed automatically within the notebook. The main libraries used are:

- Python 3.10+
- pandas, numpy, scipy
- matplotlib, seaborn
- statsmodels (SARIMA)
- PyTorch (LSTM, Transformer)
- scikit-learn
- pyarrow (Parquet I/O)

---

## How to Run

### Step 1 — Download the Dataset

1. Go to the [Harvard Dataverse page](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV)
2. Select the following files and download them (you may need to split into batches due to the 15 GB zip limit):
   - `sms-call-internet-mi-2013-11-01.txt` through `sms-call-internet-mi-2013-11-14.txt`
   - `sms-call-internet-mi-2013-12-01.txt` through `sms-call-internet-mi-2013-12-22.txt`
3. Also download `milano-grid.geojson` from the [Grid dataset page](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/QJWLFU)

### Step 2 — Organise Files in Google Drive

Create the following folder structure in your Google Drive:

```
MyDrive/
└── mobile_traffic_assignment/
    ├── raw_data/        ← place all .txt files here
    ├── processed/       ← created automatically by the notebook
    └── models/          ← created automatically by the notebook
```

### Step 3 — Open the Notebook in Google Colab

1. Upload `mobile_traffic_analysis.ipynb` to your Google Drive
2. Right-click the file → **Open with → Google Colaboratory**
3. Set the runtime to GPU: **Runtime → Change runtime type → T4 GPU → Save**

### Step 4 — Run the Notebook

Run cells sequentially from top to bottom. The notebook is divided into clearly labelled sections:

- **Environment Setup** — mounts Google Drive and installs dependencies
- **Task 1** — data loading with memory optimisation, parquet caching
- **Task 2** — exploratory data analysis and visualisation
- **Task 3** — model training and evaluation

> **Important:** The first time you run the data loading cell it will process the raw `.txt` files and save a parquet cache to Drive. Subsequent runs will load from the cache and complete in seconds.

### Step 5 — View Outputs

All figures are saved automatically to:
```
MyDrive/mobile_traffic_assignment/processed/
```

Trained model weights are saved to:
```
MyDrive/mobile_traffic_assignment/models/
```

---

## Running on Windows, Linux, or macOS (Local)

If you prefer to run locally instead of on Colab:

**1. Install dependencies**

```bash
pip install pandas numpy scipy matplotlib seaborn statsmodels scikit-learn pyarrow torch torchvision
```

**2. Modify the base path**

In the Configuration cell, change:
```python
BASE_DIR = '/content/drive/MyDrive/mobile_traffic_assignment'
```
to your local path, for example:
```python
# Windows
BASE_DIR = 'C:/Users/YourName/mobile_traffic_assignment'

# macOS / Linux
BASE_DIR = '/Users/YourName/mobile_traffic_assignment'
```

**3. Remove the Drive mount cell**

Delete or skip the cell containing:
```python
from google.colab import drive
drive.mount('/content/drive')
```

**4. Run the notebook**

```bash
jupyter notebook mobile_traffic_analysis.ipynb
```

> **Note:** Local execution requires sufficient RAM (minimum 16 GB recommended) and a CUDA-capable GPU for reasonable LSTM and Transformer training times.

---

## Key Results

Models were evaluated on three geographic areas for the test period December 16–22, 2013.

| Model | Avg MAE | Avg RMSE | Avg Train Time |
|-------|---------|----------|----------------|
| SARIMA | ~13.0 | ~48.4 | ~303s |
| LSTM | ~16.7 | ~41.6 | ~764s |
| Transformer | ~16.9 | ~42.0 | ~1154s |

> MAPE is not reported in the summary table as it is unreliable when traffic values approach zero. Full per-area metric tables are available in the notebook output and the project report.

---

## References

[1] G. Barlacchi et al., "A multi-source dataset of urban life in the city of Milan and the Province of Trentino," *Scientific Data*, vol. 2, p. 150055, 2015. https://doi.org/10.1038/sdata.2015.55

[2] Harvard Dataverse — Telecommunications Activity Dataset: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/EGZHFV

[3] Harvard Dataverse — Milan Grid Dataset: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/QJWLFU
