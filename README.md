# IPL Score Predictor :india:
![GIF](readme_resources/ipl_teams.jpg)

#### The IPL Score Predictor project is about predicting the final score of the batting team using Machine Learning.

---

## 🧑‍🔬 Lab Presentation Guide (Step-by-Step)

If you are presenting this in a lab, follow this order to explain the project logic:

### 1. The Core Objective
Explain that the goal is to predict the final total score of an IPL match based on current progress (overs, runs, wickets) and historical stadium/team trends.

### 2. The Data Foundation (`eda_feature_engineering.csv`)
*   **Source**: Historical ball-by-ball data from 2008 to 2020.
*   **Preprocessing**: We filter for matches where at least **5 overs** are completed (to ensure enough data for a stable prediction) and focus on the major active franchises.

### 3. The Technical Fix (`Model_Repair_and_Retraining.ipynb`)
*   **The Problem**: The original model was created with an old version of scikit-learn.
*   **The Solution**: You developed/used this notebook to **re-train** the model on your modern machine (Python 3.14). 
*   **Key Logic**:
    *   **Feature Encoding**: Team names are converted to numbers based on their win strength.
    *   **Scaling**: `MinMaxScaler` is used so that 'overs' (0-20) and 'runs' (0-250) are treated with equal mathematical weight.

### 4. Model Selection: Random Forest vs. Gradient Boosting
*   **Gradient Boosting**: Had higher accuracy (~85%) but was **unstable** and prone to **overfitting** (performing well on old data but failing on new data).
*   **Random Forest**: Had a lower R² score (~68%) but provided **stable, generalized predictions** that are less likely to produce wildly unrealistic numbers.

### 5. Deployment (`app.py` & `util.py`)
*   `util.py`: The "Brain". It loads the model from the `artifacts/` folder and does the math.
*   `app.py`: The "Bridge". A Flask server that takes inputs from the web form and sends them to `util.py`.

### 6. Critical Analysis: The "Modern Cricket" Gap
*   **Case Study**: If the model predicts 160-170 for a situation that actually resulted in 201 (e.g., at Chinnaswamy Stadium).
*   **Explanation (Concept Drift)**: Explain that the model is trained on 2008-2020 data. Modern T20 cricket (2023-2025) has become significantly more aggressive. This demonstrates that models need **frequent retraining** with fresh data to remain valid as the "Concept" of scoring in cricket evolves.

---

## Technologies Used
<code><img height="30" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/python/python.png"></code>
<code><img height="30" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/html/html.png"></code>
<code><img height="30" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/css/css.png"></code>
<code><img height="30" src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/javascript/javascript.png"></code>
<code><img height="30" src="https://github.com/tomchen/stack-icons/raw/master/logos/bootstrap.svg"></code>
<code><img height="30" src="https://symbols.getvecta.com/stencil_80/56_flask.3a79b5a056.jpg"></code>

## Data Source
*   IPL dataset from Kaggle (2008-2020): [Link](https://www.kaggle.com/patrickb1912/ipl-complete-dataset-20082020)

## How to use
1. Run `python app.py`.
2. Open `http://127.0.0.1:5000` in your browser.
3. Select venue, batting team, bowling team, and current match stats.
4. Click **Predict Score**.
