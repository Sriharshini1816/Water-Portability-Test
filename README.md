# 💧 Water Quality Prediction and Analysis Using Machine Learning

## 📌 About the Project
This project predicts whether water is **Potable (Safe for Drinking)** or **Non-Potable** using Machine Learning algorithms. It analyses different physical and chemical water-quality parameters to classify water samples.

The project uses Python and Scikit-learn to train and compare three machine learning models.

## 🎯 Objectives
- Analyse water-quality parameters.
- Handle missing values and preprocess the dataset.
- Build machine learning models for water potability prediction.
- Compare model performance using evaluation metrics.
- Support preliminary water-quality assessment.

## 🛠️ Technologies Used
- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## 🤖 Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## 📂 Dataset Information
**Dataset:** Water Potability Dataset

The dataset contains the following features:

| Feature | Description |
|---|---|
| pH | Acidity or alkalinity |
| Hardness | Water hardness |
| Solids | Total dissolved solids |
| Chloramines | Chloramine concentration |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity |
| Organic_carbon | Organic carbon content |
| Trihalomethanes | Trihalomethane concentration |
| Turbidity | Water clarity |
| Potability | Target variable |

**Target Values:**
- `0` – Non-Potable
- `1` – Potable

## ⚙️ Project Workflow
1. Dataset loading and exploration.
2. Missing-value identification and handling.
3. Data preprocessing and visualization.
4. Training and testing data splitting.
5. Model training using three algorithms.
6. Model evaluation and comparison.
7. Sample water-quality prediction.

## 📊 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 💻 Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## ▶️ How to Run
1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Upload the `water_potability.csv` dataset.
4. Update the dataset path if necessary.
5. Run all cells to train the models and view the results.

## 📈 Project Outputs
- Water potability distribution graph.
- Missing-value analysis.
- Correlation heatmap.
- Model performance comparison.
- Confusion matrices.
- Feature importance graphs.
- Sample water potability predictions.

## 🚀 Future Scope
- Real-time water-quality monitoring using sensors.
- Web-based or mobile application development.
- Improved predictions using larger datasets.
- Real-time alerts for potential water-quality issues.
- Integration of additional water-quality parameters.

## ⚠️ Limitations
The model provides preliminary predictions based on the available dataset. It does not certify drinking-water safety. Laboratory testing is required to confirm whether water is safe for consumption.

## 📝 Conclusion
This project demonstrates the application of Machine Learning in water-quality analysis. By comparing Logistic Regression, Decision Tree and Random Forest, it helps predict water potability and supports data-driven water-quality assessment.

## 👨‍💻 Project Details
**Project Name:** Water Quality Prediction and Analysis Using Machine Learning  
**Programme:** VOIS AICTE Batch 2 (2026–2027)  
**Domain:** Artificial Intelligence and Machine Learning
