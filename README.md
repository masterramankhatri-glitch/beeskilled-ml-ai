# BeeSkilled — Machine Learning & AI

Weekly assignments and mini projects for the BeeSkilled Machine Learning & AI course, by **Raman** (B.E. CSE — AI & ML, Chandigarh University).

## Week 1 — ML Fundamentals + Data Preprocessing
Focus: Basics of ML, Data Cleaning, Feature Engineering

- **Assignment 1:** Load a dataset using Pandas and summarize basic stats (`.info()`, `.describe()`)
- **Assignment 2:** Handle missing data using mean/median imputation
- **Assignment 3:** Encode categorical variables using LabelEncoder & OneHotEncoder
- **Mini Project 1:** Titanic Survival Prediction — Data Cleaning Project (clean missing data, encode Sex & Embarked, age distribution chart, cleaned dataset as CSV)
- **Practice Set:** Load CSV & print rows, train/test split, Linear Regression, house price prediction

Files in `Week-1/`:
- `Week1_ML_AI_Assignment_Raman.ipynb` — complete executed notebook with outputs
- `titanic_cleaned.csv` — cleaned Titanic dataset (891 rows) produced by the mini project

## Week 2 — Supervised Learning (Regression & Classification)
Focus: Model building, training, accuracy testing

- **Assignment 1:** Linear Regression on a housing dataset (predict price) — R² 0.79, RMSE $39,711
- **Assignment 2:** Logistic Regression on the Titanic dataset for survival prediction — 81.01% accuracy
- **Mini Project 2:** House Price Prediction Model on the Kaggle House Prices dataset — Linear Regression on all 37 numeric features, R² 0.82, RMSE $36,880, predicted vs actual plot
- **Practice Set:** Logistic Regression + confusion matrix (81.01%), Decision Tree vs KNN comparison (Logistic Regression best at 81.01%), Decision Tree `max_depth` tuning (best test accuracy 79.89% at depth 3; unlimited tree overfits — 97.89% train vs 78.77% test)

Files in `Week-2/`:
- `Week2_ML_AI_Assignment_Raman.ipynb` — complete executed notebook with outputs

## Week 3 — Unsupervised Learning (Clustering & Dimensionality Reduction)
Focus: Clustering, Dimensionality Reduction, Scaling

- **Assignment 1:** K-Means clustering on the Iris dataset (k=3, chosen via the Elbow method) + cluster visualisation
- **Assignment 2:** PCA dimensionality reduction to 2D — PC1 72.96% + PC2 22.85% = 95.81% of variance retained
- **Mini Project 3:** Iris Flower Clustering Project — K-Means (k=3), scatter plots, predicted clusters vs true labels: Adjusted Rand Index 0.6201, best-mapping accuracy 83.33% (125/150)
- **Practice Set:** K-Means cluster centres, cluster visualisation, PCA to 2D, explained variance ratio
- **Bonus:** Model saving/loading with joblib (scaler, K-Means, PCA) — reload verified identical

Files in `Week-3/`:
- `Week3_ML_AI_Assignment_Raman.ipynb` — complete executed notebook with outputs



## Week 4 — Major Project (Capstone): Heart Disease Prediction
Focus: Full ML pipeline, model evaluation & optimisation

- Mini Project: Heart Disease Prediction on the Kaggle Heart Disease UCI dataset (303 rows, cleaned to 297; target 160 no-disease / 137 disease)
- Logistic Regression — Accuracy 83.33%, Precision 84.62%, Recall 78.57%; Decision Tree — Accuracy 70.00%
- Confusion matrices and ROC curve plotted for both models
- Practice Set: 5-fold cross-validation on Logistic Regression (mean accuracy 82.47%); GridSearchCV-tuned SVM (best: C=0.1, rbf kernel) — Accuracy 86.67%, Precision 91.67%, Recall 78.57%; best model + scaler saved and reloaded with joblib, new-patient prediction verified

Files in `Week-4/`:
- `Week-4-Heart-Disease-Prediction.ipynb` — complete executed notebook with outputs
