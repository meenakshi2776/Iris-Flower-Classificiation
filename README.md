# 🌸 Iris Flower Classification Using Machine Learning

A machine learning project that explores the Iris dataset and classifies flowers into three species using their sepal and petal measurements.

The project combines exploratory data analysis, data visualization, supervised learning, and model evaluation using Python and Scikit-learn.

## 🎯 Project Objective

Build and evaluate classification models that predict one of three Iris species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

### Features Used

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

## ✨ Key Features

- **Exploratory Data Analysis:** Examines dataset structure, distributions, and statistical summaries.
- **Data Visualization:** Uses species distribution plots, violin plots, pair plots, and correlation heatmaps.
- **Feature Comparison:** Includes a radar chart to compare average measurements across species.
- **KNN Classification:** Implements K-Nearest Neighbors as a classification model.
- **Random Forest Classification:** Trains a Random Forest model and examines feature importance.
- **Model Evaluation:** Compares accuracy and uses a confusion matrix and classification report.
- **Sample Prediction:** Predicts the species for a sample flower using the trained Random Forest model.

## ⚙️ Project Workflow

1. Load the Iris dataset using Scikit-learn.
2. Convert the dataset into a Pandas DataFrame.
3. Explore the data using descriptive statistics.
4. Visualize feature distributions and relationships.
5. Split the data into training and testing sets (80:20).
6. Train KNN and Random Forest classifiers.
7. Evaluate both models using accuracy scores.
8. Analyze the Random Forest predictions using a confusion matrix and classification report.
9. Generate a prediction for a sample flower.

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Development Environment | Jupyter Notebook, Google Colab |

## 📊 Visualizations

The project includes the following visual analysis:

### Species Distribution
![Species Distribution](species_distribution.png)

### Feature Correlation Heatmap
![Correlation Heatmap](heatmap.png)

### Species Feature Comparison
![Radar Chart](radarchart.png)

### Random Forest Feature Importance
![Feature Importance](feature_importance.png)

## 🤖 Machine Learning Models

| Model | Purpose |
|---|---|
| K-Nearest Neighbors (KNN) | Classifies flowers based on neighboring data points |
| Random Forest Classifier | Uses an ensemble of decision trees for classification |

The models are trained using the same train-test split to compare their classification performance.

## 📈 Model Evaluation

The project evaluates model performance using:

- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, and F1-score)
- Model Accuracy Comparison

The notebook also examines Random Forest feature importance to understand which flower measurements contribute most to classification.

## 🏗️ Project Structure

```text
Iris-Flower-Classificiation/
├── iris_classification.ipynb
├── README.md
├── species_distribution.png
├── heatmap.png
├── radarchart.png
└── feature_importance.png
```

## 🚀 Getting Started

### Prerequisites

- Python 3.9 or compatible version
- Jupyter Notebook or Google Colab

### 1. Clone the repository

```bash
git clone https://github.com/meenakshi2776/Iris-Flower-Classificiation.git
cd Iris-Flower-Classificiation
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Run the notebook

```bash
jupyter notebook iris_classification.ipynb
```

You can also open the notebook directly in Google Colab.

## 🔮 Future Improvements

- Build an interactive prediction interface using Streamlit.
- Experiment with additional classification algorithms.
- Apply hyperparameter tuning to improve model performance.
- Add cross-validation for more reliable evaluation.
- Deploy the trained model as a simple web application.

## 👩‍💻 Developer

**Meenakshi Singanamala**

[GitHub](https://github.com/meenakshi2776) · [LinkedIn](https://www.linkedin.com/in/meenakshi-singanamala-610107300/)

---

⭐ If you find this project interesting, consider giving the repository a star!
