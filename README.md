📱 Predict Mobile Phone Pricing
🎯 Objective

The goal of this project is to build a classification model that predicts the price range of mobile phones based on their features. The model classifies mobiles into one of four categories:

0 → Low Cost

1 → Medium Cost

2 → High Cost

3 → Very High Cost

This helps understand how mobile specifications affect pricing in the real market.

📊 Dataset

The dataset contains 2000 mobile phone records with 20 independent features and 1 target (price_range).

Features Description:

battery_power → Battery capacity in mAh

blue → Has Bluetooth (0 = No, 1 = Yes)

clock_speed → Processor speed (GHz)

dual_sim → Dual SIM support (0 = No, 1 = Yes)

fc → Front camera (MP)

four_g → 4G support (0 = No, 1 = Yes)

int_memory → Internal memory (GB)

m_dep → Mobile depth (cm)

mobile_wt → Weight (gm)

n_cores → Number of processor cores

pc → Primary camera (MP)

px_height → Pixel resolution height

px_width → Pixel resolution width

ram → RAM (MB)

sc_h → Screen height (cm)

sc_w → Screen width (cm)

talk_time → Battery backup (hours)

three_g → 3G support (0 = No, 1 = Yes)

touch_screen → Touchscreen availability (0 = No, 1 = Yes)

wifi → WiFi support (0 = No, 1 = Yes)

price_range → Target Variable

🔎 Data Analysis & Preprocessing

No missing values found.

Outliers detected in px_height & sc_w → corrected using thresholds.

EDA (Exploratory Data Analysis) performed using plots:

Distribution of numerical features

Bar plots & count plots for categorical features

Correlation heatmap for feature dependencies

🏗️ Model Building

Two main models were implemented and compared:

1️⃣ Support Vector Machine (SVM)

Used Stratified K-Fold Cross Validation

Parameter tuning with GridSearchCV

Best model: SVC(C=50, kernel='linear')

Accuracy: 98.25%

2️⃣ Decision Tree Classifier

Applied GridSearchCV with multiple hyperparameters

Best model: DecisionTreeClassifier(criterion='entropy', max_depth=10, max_features='sqrt')

Accuracy: 68.75%

📈 Results & Insights

SVM performed significantly better (98% accuracy) compared to Decision Tree (69%).

Features like RAM, pixel resolution, and battery_power were the strongest predictors of price.

Outliers had a strong effect on Decision Tree performance, while SVM was more robust.

⚙️ Tech Stack

Language: Python 🐍

Libraries: NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, ydata_profiling, Colorama

Techniques Used:

Exploratory Data Analysis (EDA)

Feature Scaling (StandardScaler)

Cross Validation

Hyperparameter Tuning (GridSearchCV)

Model Evaluation (Classification Report, Confusion Matrix, Accuracy Score)

🚀 Future Enhancements

Try Ensemble Methods (Random Forest, XGBoost, Gradient Boosting).

Implement Feature Selection to reduce multicollinearity.

Deploy model as a Flask/Django web app for interactive predictions.
