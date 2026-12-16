# Car Price Prediction Using Machine Learning

## Project Overview

This project implements an end-to-end Machine Learning workflow to classify used cars into Budget and Premium price categories based on their characteristics.

The project uses three supervised Machine Learning classification algorithms: Logistic Regression, K-Nearest Neighbors (KNN), and Decision Tree. The best-performing model is saved using Pickle and integrated with an interactive Gradio web application.

## Problem Statement

Determining the price category of a used car can be challenging due to factors such as manufacturing year, kilometres driven, fuel type, transmission, brand and ownership history.

The objective of this project is to develop a Machine Learning classification model that predicts whether a used car belongs to the Budget or Premium category.

## Classification Categories

| Category | Selling Price | Class |
|----------|--------------|-------|
| Budget | Below ₹5,00,000 | 0 |
| Premium | ₹5,00,000 and above | 1 |

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Pickle
- Gradio
- Jupyter Notebook
- Git and GitHub

## Dataset Description

The project uses a used-car dataset containing 4,340 records and 8 attributes.

| Attribute | Description |
|-----------|-------------|
| name | Name and model of the car |
| year | Manufacturing year |
| selling_price | Selling price in INR |
| km_driven | Total kilometres driven |
| fuel | Type of fuel used |
| seller_type | Type of seller |
| transmission | Manual or automatic transmission |
| owner | Ownership history |

The selling price is converted into a binary target variable for classification. The car brand is extracted from the vehicle name.

## Machine Learning Workflow

### 1. Business Understanding

Define the real-world problem and identify the objective of classifying used cars into different price categories.

### 2. Data Loading and Preprocessing

- Load the dataset using Pandas.
- Examine dataset dimensions and data types.
- Identify missing values.
- Remove duplicate records.
- Check invalid values.
- Extract car brands.
- Encode categorical variables.
- Scale numerical features.

### 3. Exploratory Data Analysis (EDA)

Explore the dataset using different visualizations:

- Histograms
- Bar charts
- Box plots
- Scatter plots
- Selling price distribution
- Fuel type distribution
- Ownership distribution
- Manufacturing year distribution

### 4. Feature Selection and Data Splitting

Select relevant input features and create the target variable.

The dataset is divided into training, validation and testing sets to train and evaluate the classification models.

### 5. Model Building

The following classification algorithms are implemented individually.

#### Logistic Regression

A supervised classification algorithm that predicts the probability of a car belonging to a particular price category.

#### K-Nearest Neighbors (KNN)

A classification algorithm that identifies the class of a car based on the characteristics of its nearest neighbouring data points.

#### Decision Tree

A tree-based classification algorithm that makes predictions through a sequence of feature-based decisions.

### 6. Model Evaluation

The classification models are evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

### 7. Model Performance

| Algorithm | Validation Accuracy | Testing Accuracy |
|-----------|-------------------:|-----------------:|
| Logistic Regression | 83.07% | 85.20% |
| K-Nearest Neighbors | 83.60% | 81.98% |
| Decision Tree | 80.10% | 79.75% |

KNN was selected based on its highest validation accuracy.

### 8. Model Serialization

The selected Machine Learning model and its preprocessing transformations are saved using the Python Pickle library for future predictions.

### 9. Gradio Deployment

An interactive web application is developed using Gradio.

The application accepts vehicle details such as:

- Car Brand
- Manufacturing Year
- Kilometres Driven
- Fuel Type
- Seller Type
- Transmission Type
- Ownership History

It predicts whether the vehicle belongs to the Budget or Premium category.

## Project Structure

```text
Car-Price-Prediction/
│
├── Car_Price_Prediction_Project.ipynb
├── car dataset.csv
├── Car_price_prediction.csv
├── Car_price_prediction.pkl
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation and Setup

### Step 1: Download the Repository

Download the repository as a ZIP file or clone it using Git.

### Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

Alternatively, install the libraries manually:

```bash
pip install pandas numpy matplotlib scikit-learn gradio jupyter
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

Open `Car_Price_Prediction_Project.ipynb` and execute all cells sequentially.

### Step 4: Launch the Gradio Application

Execute the Gradio launch cell:

```python
iface.launch()
```

Open the generated local URL in your web browser.

## Key Features

- End-to-end Machine Learning implementation.
- Comparison of three classification algorithms.
- Automated car price category prediction.
- Exploratory data analysis with visualizations.
- Model performance comparison.
- Model saving and reloading using Pickle.
- Interactive Gradio web application.
- Beginner-friendly implementation without algorithm loops.

## Applications

- Used-car price categorization.
- Automobile market analysis.
- Decision support for used-car buyers and sellers.
- Machine Learning classification demonstrations.

## Limitations

- The model predicts price categories rather than exact selling prices.
- Predictions depend on the quality of the training dataset.
- The dataset is historical and may not reflect current market prices.
- Vehicle condition, location and other pricing factors are not included.

## Future Enhancements

- Include more recent automobile datasets.
- Add additional vehicle features.
- Implement hyperparameter tuning.
- Explore Random Forest and XGBoost classifiers.
- Improve model accuracy.
- Deploy the application on Hugging Face Spaces.

## Conclusion

This project demonstrates the complete Machine Learning lifecycle, from business understanding and data preprocessing to model training, evaluation, serialization and interactive application deployment.

## Author

**Shantanu Punwatkar**

- B.Tech in Computer Science and Engineering (AI & ML)
- Vidarbha Institute of Technology
- BS in Data Science and Applications, IIT Madras

## License

This project's original code is licensed under the MIT License. The dataset is subject to its original usage and redistribution terms.
