[Indonesia](README.md) | **English**

# Water-Bill-Prediction

Predicts household water usage and estimated water bills using **Multivariate Linear Regression**, then runs the model offline on an **ESP32** (Edge AI / TinyML) as an early warning system for water waste.

Project for the Pattern Recognition course (CCE60314), Computer Engineering Study Program, Faculty of Computer Science, Universitas Brawijaya, 2026.

## Author

- Irham Dzaki Alfaruq / 235150307111025

Supervisor: Rekyan Regasari Mardi Putri, S.T., M.T., Ph.D

## Background

Uncontrolled domestic water use can inflate monthly PDAM (municipal water utility) bills, so early detection is needed. Linear regression was chosen because:

- The target is continuous (water volume in m³).
- Features and target have a linear-progressive relationship.
- It is easy to interpret (clear coefficient weights).
- It is computationally light, suitable for microcontrollers.

## Dataset

The dataset is **simulated** inside the notebook (`np.random.seed(42)`), not real PDAM customer data. The notebook produces `data_tagihan_air_natural.csv`.

| Item | Description |
| --- | --- |
| Size | 1,200 rows (100 houses × 12 months) |
| Target | `Volume_m3` |
| Input features | `Musim`, `Jml_Anggota`, `Jml_Keran`, `Ada_Taman`, `Ada_Toko` |
| Dropped features | `No_Rumah`, `Bulan` (no direct causal effect on volume and not numeric/binary inputs) |

Feature encoding:

| Feature | Values |
| --- | --- |
| `Musim` (season) | 0 = Rainy (Jan–Mar, Oct–Dec), 1 = Dry (Apr–Sep) |
| `Jml_Anggota` (household members) | 2–6 people |
| `Jml_Keran` (taps) | members + 1 to 3 taps |
| `Ada_Taman` (has garden) | 0 = No, 1 = Yes (30% chance) |
| `Ada_Toko` (has shop) | 0 = No, 1 = Yes (15% chance) |

In the simulation, a house with a garden gets roughly +6 m³, a house with a shop roughly +10 m³, plus a dry-season increase and random noise (-3 to 3 m³). Volume is floored at 2 m³.

## Workflow

```mermaid
flowchart LR
    A[Generate dataset] --> B[80/20 split]
    B --> C[StandardScaler]
    C --> D[Train Linear Regression]
    D --> E[Evaluate R2, MAE, RMSE]
    B --> F[Retrain without scaling]
    F --> G[Convert with m2cgen]
    G --> H[model_regresi.h]
    H --> I[ESP32: pattern.ino]
```

1. Data is split 80% train and 20% test (`random_state=42`).
2. The model is evaluated using data scaled with `StandardScaler`.
3. For the ESP32, the model is **retrained without scaling** so raw input can be used directly without extra transformation formulas. Accuracy is unchanged (R² 83.08%).
4. The model is exported to C++ with the `m2cgen` library as `model_regresi.h` (about 807 bytes).

## Evaluation Results

| Metric | Value |
| --- | --- |
| R-Squared | 83.08% |
| MAE | 3.44 m³ |
| RMSE | 4.26 m³ |

The actual vs predicted plot shows points clustering near the ideal line, and the residuals form a symmetric bell shape centered around 0.

> This evaluation uses simulated data. Performance on real customer data has not been tested.

## Model Formula

```
Volume (m³) = -0.66
            + 3.35 × Musim
            + 5.28 × Jml_Anggota
            + 0.22 × Jml_Keran
            + 5.82 × Ada_Taman
            + 10.59 × Ada_Toko
```

Largest impact: **Shop** (+10.59), **Garden** (+5.82), and **Household members** (+5.28).

## ESP32 Implementation

`pattern/pattern.ino` calls the `score()` function from `model_regresi.h`, then computes the bill:

```
Bill = (Volume × Rp 4,500) + Rp 20,000
```

The per-m³ rate (Rp 4,500) and fixed fee (Rp 20,000) are static values in the code and can be changed in `pattern.ino`.

The input array order must be exactly:

```cpp
double input[5] = {Musim, Jml_Anggota, Jml_Keran, Ada_Taman, Ada_Toko};
double volume = score(input);
```

### Sample Output (Serial Monitor, 115200 baud)

| House | Profile | Input | Volume | Bill |
| --- | --- | --- | --- | --- |
| A | Dry season, 4 people, 5 taps, has garden | `{1, 4, 5, 1, 0}` | 30.78 m³ | Rp 158,505.60 |
| B | Rainy season, 2 people, 3 taps, standard house | `{0, 2, 3, 0, 0}` | 10.59 m³ | Rp 67,632.80 |

## Repository Structure

```
.
├── realpattern.ipynb          # Notebook: dataset, training, evaluation, model export
├── pattern/
│   ├── pattern.ino            # ESP32 program
│   └── model_regresi.h        # Model converted by m2cgen
├── README.md                  # Documentation (Indonesian)
└── README.en.md               # Documentation (English)
```

## Getting Started

### 1. Train and export the model (optional)

```bash
pip install numpy pandas matplotlib seaborn scikit-learn m2cgen jupyter
jupyter notebook realpattern.ipynb
```

Run all cells. The notebook produces `data_tagihan_air_natural.csv` and `model_regresi.h`. Copy `model_regresi.h` into the `pattern/` folder if you want to use the retrained model.

### 2. Run on the ESP32

1. Install the Arduino IDE and ESP32 board support.
2. Open `pattern/pattern.ino` (make sure `model_regresi.h` is in the same folder).
3. Select your ESP32 board and port, then click **Upload**.
4. Open the Serial Monitor at **115200** baud to see the predictions.

To try other cases, edit the `rumah_A` or `rumah_B` arrays in `pattern.ino`.

## Notes

- The data is simulated, so the model coefficients reflect the rules used to generate the dataset, not real water usage patterns.
- The Rp 4,500/m³ rate and Rp 20,000 fixed fee are examples only, not official PDAM tariffs.
- A linear model does not bound its predictions, so values outside the training data range should be treated with care.

## Demo
https://youtu.be/AxyXa5LsmZ4
