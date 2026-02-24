.recovery

Computed MAE between calculated and provided values

This step ensured the integrity of industrial calculations.

1.3 Feature Availability Analysis

Identified features present in training but absent in test set

Most missing features correspond to:

Output parameters

Later-stage calculations

Confirmed no data leakage was introduced

1.4 Data Preprocessing

Handled missing values

Removed anomalous zero concentrations

Removed rows with impossible total metal concentration

Aligned training and test features

Scaled features when necessary

📊 2. Exploratory Data Analysis
2.1 Metal Concentration Behavior

Analyzed how concentrations of:

Gold (Au)

Silver (Ag)

Lead (Pb)

change across stages:

Raw feed

Rougher concentrate

Final concentrate

Findings:

Gold concentration increases through purification stages

Impurities decrease progressively

Process behaves consistently with industrial expectations

2.2 Feed Particle Size Distribution

Compared train vs test particle size distributions.

Ensured:

No significant distribution drift

Model evaluation remains valid

2.3 Total Concentration Analysis

Calculated total concentration at each stage:

Raw feed total

Rougher concentrate total

Final concentrate total

Detected abnormal near-zero totals and removed anomalies to prevent model distortion.

🤖 3. Model Building
3.1 Custom Evaluation Metric – sMAPE

Used symmetric Mean Absolute Percentage Error:

𝑠
𝑀
𝐴
𝑃
𝐸
=
(
1
/
𝑛
)
∗
Σ
(
∣
𝑦
−
𝑦
^
∣
/
(
(
∣
𝑦
∣
+
∣
𝑦
^
∣
)
/
2
)
)
∗
100
sMAPE=(1/n)∗Σ(∣y−
y
^
	​

∣/((∣y∣+∣
y
^
	​

∣)/2))∗100

Final metric combines rougher and final recovery:

𝐹
𝑖
𝑛
𝑎
𝑙
𝑠
𝑀
𝐴
𝑃
𝐸
=
0.25
∗
𝑠
𝑀
𝐴
𝑃
𝐸
𝑟
𝑜
𝑢
𝑔
ℎ
𝑒
𝑟
+
0.75
∗
𝑠
𝑀
𝐴
𝑃
𝐸
𝑓
𝑖
𝑛
𝑎
𝑙
FinalsMAPE=0.25∗sMAPE
r
	​

ougher+0.75∗sMAPE
f
	​

inal

This weighted metric reflects business importance of final recovery.

3.2 Model Training

Tested multiple regression models:

Linear Regression

Decision Tree

Random Forest

Gradient Boosting

Used:

Cross-validation

Custom sMAPE scorer

Selected the model with lowest validation error.

📈 Model Evaluation

Compared cross-validation results

Tested best model on test dataset

Reported final sMAPE score

Verified no overfitting

🧠 Key Findings

Gold concentration increases logically through purification

Data anomalies significantly impact model performance

sMAPE is more appropriate than RMSE for percentage-based industrial processes

Ensemble models performed better than linear models

🛠 Technologies Used

Python

Pandas

NumPy

Matplotlib / Seaborn

Scikit-learn

Custom metric implementation

Cross-validation

💡 Skills Demonstrated

Industrial process analysis

Data validation against engineering formula

Time-dependent dataset handling

Feature availability analysis

Anomaly detection

Custom metric implementation

Regression modeling

Cross-validation strategy

Clean and structured project organization
