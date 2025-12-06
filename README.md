# Coronary Heart Disease Prediction Using Neural Networks

A machine learning project that predicts Coronary Heart Disease (CHD) using clinical and lifestyle features. This project compares three different machine learning models: Logistic Regression, Random Forest, and Neural Networks (Keras/TensorFlow) to identify the best approach for CHD prediction.

## 📋 Overview

This project analyzes a dataset of 462 patients to predict the presence of Coronary Heart Disease based on various risk factors including blood pressure, cholesterol levels, lifestyle habits, and family history. The models are evaluated using multiple metrics including accuracy, precision, recall, F1-score, and ROC-AUC.

## 🎯 Features

- **Comprehensive Data Analysis**: Exploratory data analysis with visualizations
- **Multiple ML Models**: Comparison of Logistic Regression, Random Forest, and Neural Networks
- **Robust Evaluation**: Detailed performance metrics including confusion matrices and ROC curves
- **Data Preprocessing**: Feature encoding, scaling, and train-test splitting
- **Model Persistence**: Save trained models and scalers for deployment

## 📊 Dataset

The dataset contains **462 samples** with **9 features**:
- `sbp` - Systolic Blood Pressure
- `tobacco` - Cumulative tobacco consumption
- `ldl` - Low-density lipoprotein cholesterol
- `adiposity` - Body fat percentage
- `famhist` - Family history of heart disease (Present/Absent)
- `typea` - Type-A behavior score
- `obesity` - Obesity measure
- `alcohol` - Current alcohol consumption
- `age` - Age in years

**Target Variable**: `chd` - Coronary Heart Disease (0 = No CHD, 1 = CHD)

## 🛠️ Technologies Used

- **Python 3.x**
- **NumPy** - Numerical computations
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Data visualization
- **Scikit-learn** - Machine learning models and utilities
- **TensorFlow/Keras** - Neural network implementation
- **Joblib** - Model serialization

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

2. Install required packages:
```bash
pip install numpy pandas matplotlib scikit-learn tensorflow joblib
```

## 🚀 Usage

1. Ensure the dataset file `CHDdata.csv` is in the same directory as the notebook.

2. Open and run the Jupyter notebook:
```bash
jupyter notebook Coronary_Heart_Disease_Prediction_Using_Neural_Networks.ipynb
```

3. Execute all cells sequentially to:
   - Load and explore the data
   - Preprocess features
   - Train and evaluate models
   - Compare model performance
   - Save the best model

## 📈 Model Performance

| Model | Train Accuracy | Test Accuracy | Test ROC-AUC |
|-------|---------------|---------------|--------------|
| **Logistic Regression** | 75.1% | **74.2%** | **0.818** |
| Random Forest | 100.0% | 68.8% | 0.737 |
| Neural Network | 74.0% | 72.0% | 0.788 |

**Best Model**: Logistic Regression achieved the highest test accuracy (74.2%) and ROC-AUC score (0.818).

### Classification Report (Logistic Regression - Test Set)
- **Precision**: 0.80 (Class 0), 0.62 (Class 1)
- **Recall**: 0.80 (Class 0), 0.62 (Class 1)
- **F1-Score**: 0.80 (Class 0), 0.62 (Class 1)

## 📁 Project Structure

```
.
├── Coronary_Heart_Disease_Prediction_Using_Neural_Networks.ipynb
├── CHDdata.csv
├── best_chd_model.joblib          # Saved best model
├── chd_scaler.joblib              # Saved feature scaler
└── README.md
```

## 🔬 Methodology

1. **Data Loading & Exploration**: Load dataset and perform exploratory data analysis
2. **Data Preprocessing**: 
   - Encode categorical variables (family history)
   - Split data into training (80%) and testing (20%) sets
   - Standardize features using StandardScaler
3. **Model Training**: Train three different models with appropriate hyperparameters
4. **Model Evaluation**: Compare models using multiple metrics
5. **Model Selection**: Choose best model based on ROC-AUC score
6. **Model Persistence**: Save the best model and scaler for future use

## 📝 Key Findings

- Logistic Regression performed best despite being the simplest model
- Random Forest showed signs of overfitting (100% train accuracy vs 68.8% test accuracy)
- Neural Network showed balanced performance but slightly lower than Logistic Regression
- The dataset has a class imbalance (65.3% no CHD, 34.7% CHD), which was handled using stratified splitting

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Your Name

## 🙏 Acknowledgments

- Dataset source: [Add dataset source if available]
- Thanks to the open-source community for the excellent ML libraries

