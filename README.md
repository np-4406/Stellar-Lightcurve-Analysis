# Stellar Object Classification using Machine Learning

## Project Overview
This project focuses on the classification of celestial objects using machine learning techniques applied to astronomical observational data. The dataset contains photometric measurements and redshift information collected from large sky surveys.
The objective is to analyze patterns among Stars, Galaxies, and Quasars and build an automated classification system using data science methods.


## Objectives
- Perform exploratory data analysis on astronomical data
- Visualize distributions and feature relationships
- Train a machine learning model for classification
- Evaluate model performance using scientific metrics
- Compare model behavior under different preprocessing techniques


## Dataset
The dataset is derived from the Sloan Digital Sky Survey (SDSS) and includes observational parameters such as:
- Alpha and Delta (sky coordinates)
- Photometric filter measurements (u, g, r, i, z)
- Redshift values
- Object class labels (STAR, GALAXY, QSO)


## Project Workflow

### 1. Data Loading
Dataset imported using Pandas and inspected for structure and quality.

### 2. Data Exploration
- Statistical summaries
- Data type inspection
- Missing value verification

### 3. Visual Analysis
- Class distribution visualization
- Redshift distribution analysis
- Feature correlation heatmap
- Pie chart representation of object classes

### 4. Machine Learning Model
A Random Forest Classifier was trained to predict celestial object types based on observational features.

### 5. Model Evaluation
- Accuracy Score
- Classification Report
- Accuracy Visualization

### 6. Confusion Matrix
Visual evaluation of classification performance across object categories.

### 7. Feature Importance
Analysis of which astronomical measurements contribute most to classification.

### 8. Model Comparison
Performance comparison between Random Forest and Logistic Regression models.

### 9. Cross Validation
Model stability evaluated using 5-fold cross-validation.


## Results
- Model Used: Random Forest Classifier
- Accuracy Achieved: **97.8%**
- Cross-validation confirmed strong generalization performance.
The results demonstrate that machine learning models can effectively assist astronomical surveys in automated object classification.


## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code


## Project Structure
```
stellar-lightcurve-analysis/
│
├── data/
│   └── raw/
│       └── star_classification.csv
│
├── notebook/
│   └── stellar_analysis.ipynb
│
├── images/
│   ├── class_distribution.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── requirements.txt
└── README.md
```
This structure ensures reproducibility and organized separation between data, analysis, and generated outputs.


## How to Run the Project
1. Clone the repository:
```
git clone <your-repository-link>
```
2. Install dependencies:
```
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```
3. Open the notebook:
Open the project folder in VS Code and navigate to:
```
notebook/stellar_analysis.ipynb
```
(or run `jupyter notebook` in terminal and open the notebook.)
4. Run all cells.
Click **Run All** to execute the complete analysis and generate results and visualizations.


## Key Insights
- Redshift plays a significant role in distinguishing celestial object types.
- Ensemble models capture complex non-linear relationships in astronomical data.
- Machine learning enables scalable analysis for large sky surveys.


## Future Improvements
- Hyperparameter tuning
- Deep learning approaches
- Larger astronomical datasets
- Real-time classification pipelines


## Author
Nandini Pandey  
B.Tech Student | Aspiring Data Analyst  
Interested in Data Science, AI, and Astronomical Data Analysis

## License
This project is created for educational and research purposes.