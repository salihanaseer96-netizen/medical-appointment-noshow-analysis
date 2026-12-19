# Medical Appointment No-Show Prediction & Scheduling Analysis

Dataset: Medical Appointment No-Shows (Kaggle)
File: `medical_appointment_noshow_analysis.ipynb`
Clean, engineer scheduling features, visualize correlations, and compare classifiers across 110,527 hospital appointment records.

### Steps Performed
- **Date Normalization & Feature Engineering:**
  - Converted `ScheduledDay` and `AppointmentDay` timestamps → normalized dates.
  - Engineered `WaitingDays` (lead time in days between booking and appointment) and segmented into 4 tiers (`Same Day`, `1–7 Days`, `8–30 Days`, `30+ Days`).
- **Outlier & Anomaly Removal:**
  - Invalid ages removed → 6 rows (`-1` and `115`).
  - Negative waiting days removed → 5 rows where appointment date preceded booking date.
- **Exploratory Visualization & Correlation Analysis:**
  - Built a 4-panel dashboard (lead-time bar chart, age density plot, SMS reminder comparison, and 8-variable correlation heatmap).
- **Predictive Modeling:**
  - Compared Logistic Regression vs. Random Forest (`max_depth=8`) on an 80/20 train-test split.

### 📂 Files in this Repository
- `medical_appointment_noshow_analysis.ipynb` → full Python notebook with cleaning, 4-panel dashboard, and ROC curve comparison
- `README.md` → summary of methodology and model performance

### ✅ Key Results
- Rows cleaned from **110,527 → 110,516 valid appointments** (**20.2% baseline no-show rate**)
- **Booking lead time:** Same-day visits showed **< 5%** no-shows vs. **> 30%** for visits booked 8+ days ahead (`r = 0.19`)
- **Confounding SMS pattern:** Identified strong positive correlation between `SMS_received` and `WaitingDays` (`r = 0.40`)
- **Model comparison:** Random Forest achieved **ROC-AUC = 0.727** vs. Logistic Regression **ROC-AUC = 0.658**
