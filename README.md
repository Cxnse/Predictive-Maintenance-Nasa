# Aircraft Engine Predictive Maintenance (Kestirimci Bakım) using NASA CMAPSS

This project implements a machine learning pipeline to predict the **Remaining Useful Life (RUL - Kalan Faydalı Ömür)** of aircraft engines. By analyzing high-fidelity sensor data, the model estimates how many more flight cycles an engine can operate before requiring maintenance.

## 📊 Model Performance
The current model uses a **Random Forest Regressor** and achieved the following results on the FD001 dataset:
* **RMSE (Root Mean Squared Error):** 41.33
* **R2 Score:** 0.63

## 🛠️ Project Workflow (İş Akışı)
1. **Data Ingestion (Veri Girişi):** Loading NASA CMAPSS trajectory data.
2. **Feature Engineering (Özellik Mühendisliği):** Calculating RUL (Remaining Useful Life) labels for each cycle.
3. **Data Cleaning (Veri Temizleme):** Removing "Useless Sensors" (Sabit değerli sensörler) based on low standard deviation.
4. **Model Training (Model Eğitimi):** Training a Random Forest model with optimized parameters.
5. **Inference (Tahmin):** Predicting RUL for unseen test engines.

## 🔍 Feature Importance (Sensör Analizi)
The model identified the following sensors as the most critical indicators of engine health:
1. **s_11 (HPC Outlet Temp):** ~40% importance
2. **s_9 (LPC Speed):** ~12% importance
3. **s_4 (LPC Outlet Temp):** ~12% importance

## 📂 Project Structure
* `data/`: Contains `train_FD001.txt` and `test_FD001.txt`.
* `models/`: Saved `.joblib` files for model deployment.
* `notebooks/`: Jupyter notebook containing the full analysis.
* `tahmin_basarisi.png`: Visualization of predicted vs. actual RUL.

## 🚀 How to Use
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`.
3. Run the analysis in `notebooks/1_data_prep.ipynb`.