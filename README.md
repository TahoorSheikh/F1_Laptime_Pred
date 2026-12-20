
# F1 Lap Time Prediction

## Project Overview

This project explores Formula 1 lap-time prediction using FastF1 race data and machine learning.

The current analysis focuses on a track and driver-specific model for the **2026 Singapore Grand Prix**, using Max Verstappen's (VER) quick laps to predict lap duration based on:

- Tyre compound
- Tyre life
- Estimated fuel load

The project demonstrates an exploratory data science and machine learning workflow rather than a production-grade race strategy prediction system.

## Model Performance

The model uses scikit-learn's `GradientBoostingRegressor`.

| Metric | Result |
| :--- | ---: |
| Mean Absolute Error (MAE) | 0.21365 s |
| Mean Squared Error (MSE) | 0.08223 s |
| Root Mean Squared Error (RMSE) | 0.28676 s |

On the 55-row dataset, the model achieved an average absolute holdout error of approximately **0.21 seconds** and an RMSE of approximately **0.29 seconds**.

These results are specific to the selected driver, circuit, filtering criteria, feature engineering, and train/test split.

## Methodology

### 1. Data Collection

- Load the 2026 Singapore Grand Prix race session using FastF1.
- Filter session laps to Max Verstappen (`VER`).
- Apply `pick_quicklaps()` to select representative quick laps.
- Convert lap times from timedeltas to seconds.

### 2. Data Preprocessing

The initial dataset contains the following variables:

| Variable | Description | Role |
| :--- | :--- | :--- |
| `LapTime` | Lap duration in seconds | Target |
| `Compound` | Tyre compound | Feature |
| `TyreLife` | Number of laps completed on the tyre | Feature |
| `Fuel` | Estimated remaining fuel proportion | Engineered feature |

Preprocessing includes:

- Removing the opening row of the filtered dataset.
- Checking for missing values.
- Encoding categorical variables.
- Engineering an estimated fuel-load feature.

### 3. Feature Engineering

#### Tyre Compound Encoding

Tyre compounds are mapped to numerical values:

| Compound | Encoded Value |
| :--- | ---: |
| SOFT | 0 |
| MEDIUM | 1 |
| HARD | 2 |

#### Estimated Fuel Load

Fuel load is represented using a decreasing positional proxy across the filtered race sequence.

The first retained observation has a fuel value of approximately `0.982`, decreasing toward zero at the final retained lap.

This feature approximates the effect of decreasing fuel load throughout a race. It does not represent measured fuel mass or an actual fuel consumption model.

### 4. Train/Test Split

The dataset is divided using scikit-learn's `train_test_split`.

- Training set: 75%
- Testing set: 25%
- Random state: 42

No separate validation set or cross-validation procedure is currently implemented.

### 5. Model Training

The model uses a **Gradient Boosting Regressor**, an ensemble learning algorithm that sequentially combines regression trees to minimize prediction error.

The implementation uses:

- Default scikit-learn hyperparameters
- Three input features: `Compound`, `TyreLife`, and `Fuel`
- Continuous target variable: `LapTime`

### 6. Model Evaluation

Model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Actual versus predicted lap-time visualization
- Residual analysis

## Repository Structure

```text
F1_Laptime_Pred/
├── Analysis.ipynb
├── README.md
└── cache/
```

- `Analysis.ipynb` — Data preprocessing, exploratory analysis, model training, and evaluation.
- `README.md` — Project documentation.
- `cache/` — FastF1 session data, generated when running the notebook.

## Technologies Used

| Technology | Purpose |
| :--- | :--- |
| Python | Programming language |
| pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| scikit-learn | Machine learning |
| FastF1 | Formula 1 data acquisition |
| Jupyter Notebook | Interactive development |

## Installation and Usage

### 1. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn fastf1 jupyter
```

### 2. Launch Jupyter Notebook

From the project directory, run:

```bash
jupyter notebook Analysis.ipynb
```

### 3. Run the Analysis

Execute the notebook cells sequentially.

FastF1 will retrieve session data or load previously cached data when available.

Access to session data may require FastF1 authentication and a compatible library version.

## Limitations

- Fuel load is estimated rather than physically measured.
- Ordinal tyre encoding introduces an artificial ordering between compounds.
- The dataset is limited to one driver and one race.
- Random train/test splitting may introduce optimistic results due to temporal dependencies between laps.
- No cross-validation or hyperparameter optimization is performed.
- Weather, traffic, track evolution, safety-car periods, and vehicle characteristics are not explicitly modeled.
- Results should not be generalized to other drivers, circuits, or race sessions.

## Future Improvements

- [ ] Implement a more realistic fuel consumption model.
- [ ] Experiment with one-hot encoding for tyre compounds.
- [ ] Incorporate weather and track conditions.
- [ ] Include tyre-stint and degradation features.
- [ ] Implement chronological and stint-based validation.
- [ ] Perform hyperparameter optimization.
- [ ] Compare alternative regression algorithms.
- [ ] Expand the dataset across drivers and circuits.
- [ ] Develop a reproducible machine learning pipeline.

## Disclaimer

This project is intended for educational and personal use and is not affiliated with Formula 1, FIA, or any Formula 1 team.
