# Wadi-Fitness-Clubs
Machine learning capstone project developed as part of the Advanced Machine Learning Methods training program at SDAIA Academy.

Wadi-Fitness-Clubs
Machine learning capstone project developed as part of the Advanced Machine Learning Methods training program at SDAIA Academy.
نقطة تعداد SDAIA Academy: https://github.com/SDAIAAcademy
نقطة تعداد Course Resources: https://github.com/SDAIAAcademy/ae-201
Overview
Predicts membership non-renewal (lapsed = 1) at Wadi Fitness Clubs prior to expiry to prioritize retention outreach under a SAR 25 call cost, SAR 600 lapse loss, 25% success rate, and 20% monthly capacity cap.
Evaluation
Evaluated using time-series cross-validation (TimeSeriesSplit, gap=1), PR-AUC (AP), ROC-AUC, probability calibration (Brier score, log loss), and expected net savings per row (saving_per_row), followed by slice error analysis across membership plans, paired member-cluster bootstrap comparison (MIN_EFFECT = 2.0 SAR/row), and a single final evaluation on the held-out test months

- SDAIA Academy: https://github.com/SDAIAAcademy

- Course Resources: https://github.com/SDAIAAcademy/ae-201
Predicts membership non-renewal (lapsed = 1) at Wadi Fitness Clubs prior to expiry to prioritize retention outreach under a SAR 25 call cost, SAR 600 lapse loss, 25% success rate, and 20% monthly capacity cap.
