Credit Card Fraud Detection & Real-Time Alert System Analysis


Business Problem

Financial institutions face a constant trade-off in fraud prevention: overly aggressive rules block legitimate customers and cause checkout friction, while lenient rules result in heavy financial losses.

This project investigates 1.85 million credit card transactions to answer two core business questions:

1. Which behavioral, temporal, monetary, and geographic transaction patterns consistently signal fraudulent behavior?
2. What specific real-time alert triggers should be deployed to maximize fraud loss prevention while minimizing false positives?

--- ---
Executive Summary & Key Findings

Across 1,852,394 transactions totaling $5.12M in fraudulent losses (0.52% baseline fraud rate), exploratory analysis revealed clear behavioral risk concentration:

•  Late-Night Vulnerability (10:00 PM – 03:59 AM): Fraud rates surge 5x above the baseline during overnight hours, peaking at 2.60% at 10:00 PM and 2.55% at 11:00 PM.

•  High-Value & Category Concentration: Online retail (Shopping Net) and in-person grocery (Grocery Pos) experience the steepest fraud rates, especially on mid-to-high value transactions ($300+).

•  Demographic & Geographic Nuances:
	•  Cardholders aged 51–65 (0.66% fraud rate) and 65+ (0.67% fraud rate) suffer both higher fraud incidence and higher average losses per incident (~$567 vs. $478 for ages 36–50).
		
•  Fraud splits nearly evenly by gender (~50/50), confirming that alert triggers should rely on behavioral signals rather than gender.
	
	
•  Straight-line distance between cardholder home and merchant (~76 km average) showed uniform distribution across legitimate and fraudulent transactions, proving that static distance cutoffs alone are ineffective without time and amount context.

Recommended Real-Time Alert Triggers & Impact

By simulating rule thresholds in Python and validating them via DAX in Power BI, a two-tier real-time trigger rulebook was designed:

Rule ID	Trigger Condition	Recommended Action

Trigger 1
	Amount > $300 AND Time between 10:00 PM – 03:59 AM	Block & Require Instant OTP
	
Trigger 2
	Amount > $800 (Any Time of Day)	Step-Up Push Verification
	
Trigger 3
	Shopping Net / Grocery Pos OR Cardholder Age 51+	Elevated Risk Score & SMS Alert

Recommended Real-Time Alert Triggers & ImpactExport to Sheets

Simulated Business Impact

•  86.60% of total fraudulent dollars intercepted in real time

•  $4.43M in direct fraud losses prevented (out of $5.12M total exposure)

•  0.66% false positive rate (99.34% of legitimate customer transactions pass friction-free)

Tech Stack & Methodology


1. Data Wrangling & Feature Engineering (Python)

•  Dataset Consolidation: Combined fraudTrain.csv and fraudTest.csv (Credit Card Transactions Fraud Detection Dataset) into a continuous 2-year timeline (2019–2020, 1,852,394 records).

•  Data Cleaning: Stripped noisy fraud_ prefixes from merchant names, standardized merchant categories and gender labels, audited missing/duplicate records (0 nulls/duplicates), and optimized schema size for BI performance.

•  Feature Engineering: Extracted hour, day_of_week, month_year, and is_late_night flags; computed cardholder age and age_group brackets; binned amt into spending tiers (<$10 to $1000+); and calculated Haversine distance_km between cardholder and merchant coordinates.

2. Interactive Business Intelligence Dashboard (Power BI)

Designed a 2-page decision-support report powered by custom DAX measures (Fraud Rate %, Total Fraud Loss $, Fraud Dollars Caught %, False Positive Rate %):

•  Page 1 — Fraud Pattern Discovery: Features headline KPI cards, a Day of Week × Hour conditional-formatted risk heatmap, category and amount bracket breakdowns, regional US state risk mapping, and demographic slices.

•  Page 2 — Real-Time Alert Simulator: Evaluates the proposed alert rulebook, contrasting flagged vs. unflagged risk rates alongside dollar savings and customer friction metrics.

