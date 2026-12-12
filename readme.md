
IEEE-CIS Fraud Detection: Cost-Sensitive ML Pipeline


Overview & Goals

Standard fraud models using a default 0.50 probability threshold ignore the asymmetric cost of missed fraud versus false alarms. This project builds an end-to-end LightGBM fraud detection pipeline focused on minimizing total financial loss through domain feature engineering, threshold optimization, and SHAP explainability.

Data Source & Tools

• Dataset: IEEE-CIS Fraud Detection (Vesta Corporation / Kaggle) — evaluated on 118,108 validation transactions (3.44% fraud rate: 4,064 fraud vs. 114,044 legitimate).
• Tech Stack: Python 3.11, pandas, numpy (custom numeric memory downcasting), LightGBM, scikit-learn, SHAP, matplotlib.

Key Performance Indicators (Validation Set)


Strategy	          Threshold	               Total Loss     	Savings vs. No Model      Savings vs. Default
No Fraud Model	              —	                      $609,934.31	          —	                         —
Default Classifier	    0.50	              $434,683.25	$175,251.06 (-28.7%)	                 —
Cost-Optimized Model	    0.02	              $192,170.86	$417,763.45 (-68.5%)      $242,512.39 (-55.8%)

• At Optimal Threshold (0.02): 83% Fraud Recall (catch rate), 86% Legitimate Recall (pass rate), 17% Fraud Precision, and 86% Overall Accuracy.

Key Insights & Deployment Strategy

• Top SHAP Drivers: Engineered card-address features (card1_addr1, card1_addr1_freq) ranked #1 and #2, followed by C13, P_emaildomain, TransactionAmt, and TransactionAmt_decimal. Rare card-address pairings strongly signaled fraud.
• Recommended Policy: Use a tiered approach—auto-approve below 0.02, trigger step-up authentication (3DS/OTP) between 0.02 and 0.50, and auto-block above 0.50.
