Dataset Chosen:
Heart Disease dataset from UCI Machine Learning Repository.
It contains details about patients such as age, sex, chest pain type, cholesterol, resting blood pressure, etc., and the target variable indicates whether a person has heart disease or not (1 = Yes, 0 = No).
1. Data Understanding and Cleaning

The dataset had 303 rows and 14 columns.
I first checked for missing values and found that there were none, but I still wrote a small code block to handle missing values in case any appear later.

For numerical columns, I replaced missing data using the mean value.

For categorical columns, I used the mode (most frequent) value.

This ensures the data is clean and consistent for further processing.
2. Encoding and Feature Scaling

Categorical columns such as sex, cp, fbs, restecg, etc., were encoded using One-Hot Encoding.
This converts categories into binary form so that machine learning models can understand them.
Then I applied StandardScaler to standardize all numeric features, bringing them to the same scale (mean = 0, std = 1).
3. Dimensionality Reduction (PCA)

I applied Principal Component Analysis (PCA) to reduce dimensions and visualize feature space.
The first two components captured around 33% of the total variance.
I also plotted a scatter graph of the two components which clearly showed separation patterns between classes (healthy vs diseased).
4. Feature Selection

Using SelectKBest (ANOVA F-test), I selected the top 5 most important features influencing the target.
This helps reduce model complexity and focuses on only the most relevant predictors.
5. Data Visualization

I plotted a correlation heatmap to check relationships between all variables.
The graph helped identify which factors are more strongly related to heart disease (like cp, thalach, oldpeak, etc.).
6. Observations & Insights

Data is clean and balanced.

Standardization and encoding helped make all features comparable.

PCA plot visually shows how features combine to separate healthy vs. heart disease patients.

Selected top features (based on F-score) can be used for model building.
7. Ethical Concern

Since the dataset includes gender, we must be careful not to let the model unfairly predict outcomes based on gender bias.
To mitigate this, we can check model fairness and remove any sensitive variable like gender if it causes bias.
