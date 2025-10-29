# 🩺 Heart Disease Prediction Using Machine Learning

This project focuses on building and evaluating machine learning models to predict the presence of heart disease in patients using clinical data. The work is implemented in a Jupyter Notebook and utilizes a widely recognized public health dataset.

## 🎯 Goal

The primary objective is to develop a predictive model that can classify whether a patient has heart disease (Presence) or not (Absence) based on a set of input medical parameters. This can serve as a preliminary, non-diagnostic tool to assist medical professionals in early risk assessment.

## 💾 Dataset

This project uses the **UCI Cleveland Heart Disease Dataset**, which is a benchmark dataset for machine learning classification tasks in healthcare.

* **File:** `processed.cleveland(1).data`
* **Source:** UCI Machine Learning Repository
* **Instances:** 303 (after cleaning)
* **Features:** 14 attributes (13 independent variables, 1 target variable)

The key attributes used for prediction include:
| Feature | Description |
| :--- | :--- |
| `age` | Age in years |
| `sex` | Sex (1 = male; 0 = female) |
| `cp` | Chest pain type (4 values) |
| `trestbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise induced angina (1 = yes; 0 = no) |
| `target` | Diagnosis (0 = No Disease, 1 = Disease) |

## 💻 Project Workflow

The analysis is contained within the `Heart Disease Prediction.ipynb` Jupyter Notebook and follows a standard Machine Learning pipeline:

1.  **Data Loading and Initial Exploration:** Loading the dataset and performing initial checks (e.g., handling missing values, identifying data types).
2.  **Data Preprocessing:** Transforming and scaling features to prepare them for model training (e.g., using One-Hot Encoding for categorical variables).
3.  **Model Selection & Training:** Implementing and training various classification algorithms.
4.  **Model Evaluation:** Assessing the performance of each model using metrics like **Accuracy**, **Precision**, **Recall**, and the **F1-Score**.
5.  **Conclusion:** Identifying the best-performing model for the prediction task.

## 🚀 Key Findings

* **Best Performing Model:** **Naive Bayes**
* **Achieved Accuracy:** **91%** (as per the notebook analysis)

The notebook also compares the performance of the chosen models against results found in relevant academic literature.

## 🛠️ How to Run the Project Locally

To replicate the analysis and results, you need Python and a few common data science libraries.

### Prerequisites

1.  **Python:** Ensure you have Python installed (version 3.6+ is recommended).
2.  **Required Libraries:**

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/your-username/Heart-Disease-Prediction-Using-Machine-Learning.git](https://github.com/your-username/Heart-Disease-Prediction-Using-Machine-Learning.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd Heart-Disease-Prediction-Using-Machine-Learning
    ```
3.  **Install dependencies:**
    The notebook primarily uses: `pandas`, `numpy`, `matplotlib`, `seaborn`, and `scikit-learn`.
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn jupyter
    ```
4.  **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
5.  **Open the file:** Click on `Heart Disease Prediction.ipynb` in your browser to run the analysis.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file (if you add one) for details.

---
**Disclaimer:** *This project is for educational and demonstrative purposes only and should not be used for actual medical diagnosis.*
