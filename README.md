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

## 🚀 Getting Started

Follow these steps to set up and run the IPL Score Predictor on your local machine.

### 1. Prerequisites
- **Python 3.14** (The project was developed/tested with this version)

### 2. Setup (If you downloaded the ZIP)
1. **Extract** the downloaded ZIP file to a folder.
2. **Open a Terminal** (Command Prompt or PowerShell) inside that folder.

### 3. Create & Activate Virtual Environment
It is highly recommended to use a virtual environment to keep your project dependencies isolated.

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
python -m venv venv
.\venv\Scripts\activate
```

**Linux/macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Requirements
Once the virtual environment is active, install all the required libraries:
```bash
pip install -r requirements.txt
```

### 5. Run the Application
Start the Flask development server:
```bash
python app.py
```

### 6. Usage
1. Open your browser and go to: [http://127.0.0.1:5000](http://127.0.0.1:5000)
2. Select the **Venue**, **Batting Team**, and **Bowling Team**.
3. Enter the current match status (Overs, Runs, Wickets).
4. Click **Predict Score** to see the estimated final total!

---

### ⚠️ Common Issues
- **Port 5000 already in use**: If you see an error like `Address already in use`, it means another app is using port 5000. You can change the port in `app.py` or stop the other application.
- **Python Version**: If you have multiple versions of Python installed, make sure to use the one that matches the project's requirements.
