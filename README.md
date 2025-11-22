# Credit Card Fraud Detection

**Author:** Abhinav Singh  
**Email:** abhinavsingh19604@gmail.com  
**LinkedIn:** [Abhinav Singh](https://www.linkedin.com/in/abhinav-singh-a33026269/)

## Project Overview

This project focuses on detecting fraudulent credit card transactions using machine learning techniques. It analyzes a dataset of anonymized credit card transactions from Kaggle - [Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud) - to identify patterns that distinguish fraudulent transactions from legitimate ones.

### Objectives

- Perform comprehensive Exploratory Data Analysis (EDA) to understand transaction patterns
- Visualize key features and their relationships with fraud detection
- Handle imbalanced dataset challenges (fraudulent transactions are rare)
- Build and evaluate machine learning models for fraud detection
- Focus on metrics suitable for imbalanced classification (Sensitivity, Specificity, Precision, Recall)

## Key Features

- **Data Preprocessing:** Handling missing values, scaling, and feature engineering
- **Exploratory Data Analysis:** In-depth statistical analysis and visualization
- **Imbalanced Data Handling:** Techniques to address class imbalance
- **Model Building:** Implementation of various ML algorithms
- **Performance Evaluation:** Focus on Sensitivity (True Positive Rate) and Specificity (True Negative Rate)

## Dataset Information

The dataset contains transactions made by credit cards in September 2013 by European cardholders. It presents transactions that occurred over two days, with:

- **284,807** total transactions
- **492** fraudulent transactions (0.172% of all transactions)
- **30** anonymized features (V1-V28) obtained via PCA transformation
- **Time** and **Amount** features (not transformed)
- **Class** label (1 for fraud, 0 for legitimate)

### Data Characteristics
- Highly imbalanced dataset
- Features V1-V28 are principal components obtained with PCA
- Only 'Time' and 'Amount' have not been transformed with PCA
- No missing values in the dataset

## Technologies Used

- **Python 3.5+**
- **Jupyter Notebook** - Interactive development environment
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms and tools
- **Additional libraries** - See requirements.txt for complete list

## Project Structure

```
credit-card-fraud-detection/
├── Data/
│   ├── compressed_creditcard.csv.zip    # Compressed dataset
│   └── Data Description.txt             # Dataset information
├── Visualization/
│   ├── FeaturesViz.PNG                  # Feature distribution plots
│   ├── Heatmap.PNG                      # Correlation heatmap
│   └── Transaction VS Amount.PNG        # Transaction amount analysis
├── Credit Card Fraud Detection.ipynb    # Main Jupyter notebook
├── Credit Card Fraud Detection.py       # Python script version
├── requirements.txt                     # Project dependencies
└── README.md                            # Project documentation
```

## Installation

### Prerequisites
- Python 3.5 or higher
- pip package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd credit-card-fraud-detection
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

4. **Extract the dataset**
   - Unzip `Data/compressed_creditcard.csv.zip` in the Data folder

5. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## Usage

1. Open `Credit Card Fraud Detection.ipynb` in Jupyter Notebook
2. Run cells sequentially to:
   - Load and explore the dataset
   - Visualize data distributions and correlations
   - Preprocess the data
   - Train and evaluate machine learning models
   - Analyze model performance

The notebook includes detailed markdown cells explaining each step of the analysis.

## Analysis Highlights

### Data Exploration
- Statistical summary of features
- Distribution analysis of fraud vs. legitimate transactions
- Correlation analysis between features
- Time-based transaction patterns
- Amount distribution comparison

### Visualization
- Feature distribution plots
- Correlation heatmap
- Transaction amount analysis
- Class imbalance visualization

### Model Evaluation Metrics
Given the highly imbalanced nature of the dataset, we focus on:
- **Sensitivity (Recall):** Ability to detect actual fraud cases
- **Specificity:** Ability to correctly identify legitimate transactions
- **Precision:** Accuracy of fraud predictions
- **F1-Score:** Harmonic mean of Precision and Recall
- **ROC-AUC:** Overall model discrimination ability

## Learning Outcomes

This project demonstrates:
- Handling highly imbalanced datasets
- Appropriate metric selection for fraud detection
- Feature engineering and selection techniques
- Model evaluation beyond accuracy
- Real-world application of machine learning

## Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some amazing feature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open a Pull Request**

## License

This project is open source and available for educational purposes.

## Contact

**Abhinav Singh**
- Email: abhinavsingh19604@gmail.com
- LinkedIn: [Abhinav Singh](https://www.linkedin.com/in/abhinav-singh-a33026269/)

## Acknowledgments

- Dataset provided by [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- Machine Learning Group - Université Libre de Bruxelles (ULB)
- Worldline and the Machine Learning Group for collaboration

---

**Star this repository if you find it helpful!**
