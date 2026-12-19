Medical Appointment No-Show Prediction & Scheduling Analysis
Overview
Missed medical appointments disrupt clinic capacity and patient continuity of care. This project analyzes 110,527 hospital appointment records (14 variables) to identify operational and clinical drivers of appointment no-shows and compare linear versus tree-based predictive models.
Data Cleaning & Feature Engineering
1. Date Parsing & Lead-Time Feature: Converted ScheduledDay and AppointmentDay timestamps to normalized dates and engineered WaitingDays (lead time in days between booking and appointment).
2. Outlier & Anomaly Removal: Removed 6 invalid age records (-1 and 115) and 5 records with negative waiting days, yielding 110,516 valid appointments with an overall baseline no-show rate of 20.2%.
3. Lead-Time Segmentation: Grouped appointments into four scheduling tiers (Same Day, 1-7 Days, 8-30 Days, and 30+ Days) to evaluate scheduling delay effects.
Exploratory & Correlation Findings
1. Booking Lead Time: Same-day appointments showed a no-show rate below 5%, whereas appointments scheduled 8-30 days or 30+ days ahead exceeded 30% missed visits (r = 0.19 with no-show status).
2. Confounding SMS Reminder Pattern: While raw averages showed higher no-show rates among SMS recipients, the correlation heatmap revealed a strong positive correlation between SMS_received and WaitingDays (r = 0.40), indicating that SMS reminders were primarily triggered for advance bookings rather than same-day visits.
Model Comparison
1. Logistic Regression: Achieved ROC-AUC = 0.658 on an 80/20 train-test split using clinical and scheduling predictors (Age, WaitingDays, Scholarship, Hipertension, Diabetes, Alcoholism, SMS_received).
2. Random Forest Classifier (max_depth=8): Achieved ROC-AUC = 0.727 on the same test set, capturing non-linear interactions between waiting time, age, and reminder status.
Tools Used
1. Python: pandas, seaborn, matplotlib, scikit-learn
2. Notebook: medical_appointment_noshow_analysis.ipynb

1. Python: pandas, seaborn, matplotlib, scikit-learn
2. Notebook: medical_appointment_noshow_analysis.ipynb
