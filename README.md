# Task 01 – Python Programming, Data Analysis & Visualization

## Devixo Solutions AI/ML Internship

### Project Overview
This project performs exploratory data analysis (EDA), data cleaning, descriptive statistics, correlation analysis, and data visualization on the Titanic passenger dataset.

The analysis is based on the Kaggle Titanic competition training dataset (`train.csv`). The dataset contains 891 passenger records and 12 original columns, including the target variable `Survived`.

## Objective
The main objectives are to:

- Load and understand a real-world dataset using Pandas.
- Identify and handle missing values and duplicate records.
- Check data types and invalid values.
- Perform descriptive statistical analysis.
- Study relationships between important numerical variables using correlation.
- Create at least 10 different visualizations.
- Extract meaningful insights from the analysis.
- Document the complete workflow in a reproducible GitHub project.

## Dataset Source
Kaggle – Titanic: Machine Learning from Disaster

https://www.kaggle.com/competitions/titanic/data

The Kaggle competition documentation states that `train.csv` contains 891 passenger records and includes the survival outcome. The project keeps a copy of that training data as `dataset/dataset.csv` so the notebook can be reproduced locally from the repository.

## Dataset Features

| Column | Description |
|---|---|
| PassengerId | Unique passenger identifier |
| Survived | Survival outcome: 0 = did not survive, 1 = survived |
| Pclass | Passenger ticket class: 1, 2, or 3 |
| Name | Passenger name |
| Sex | Passenger sex |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Ticket | Ticket number |
| Fare | Passenger fare |
| Cabin | Cabin number, where available |
| Embarked | Port of embarkation |

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Project Workflow

1. Import Python libraries.
2. Load the dataset.
3. Inspect the first, last, and random records.
4. Check dataset dimensions and data types.
5. Analyze missing values.
6. Handle missing values.
7. Check and remove duplicate records.
8. Rename selected columns for readability.
9. Check invalid values.
10. Verify the cleaned dataset.
11. Calculate mean, median, mode, and standard deviation.
12. Perform correlation analysis.
13. Create 10 required visualizations.
14. Extract 10+ findings/insights.
15. Write the final conclusion.

## Visualizations

The project includes these 10 visualizations:

1. Histogram – Age Distribution
2. Bar Chart – Survival Rate by Passenger Class
3. Pie Chart – Gender Distribution
4. Scatter Plot – Age vs Fare
5. Line Chart – Average Fare by Passenger Class
6. Box Plot – Age by Survival Status
7. Correlation Heatmap
8. Count Plot – Port of Embarkation and Survival
9. Pair Plot
10. Violin Plot – Fare Distribution by Passenger Class

All exported graphs are stored in the `images/` folder.

## Key Findings

- Overall survival rate in the analyzed dataset is 38.38%.
- Female passengers had a substantially higher observed survival rate than male passengers.
- Survival rates differed strongly across passenger classes.
- Fare has a positive correlation with survival in the analyzed data.
- Passenger class has a negative correlation with the binary survival variable because lower class numbers represent higher classes.
- Having a recorded cabin is positively associated with survival and also relates to passenger class.
- First-class passengers paid substantially higher average fares than second- and third-class passengers.
- Age has only a weak linear correlation with survival in the analyzed dataset.
- Survival rates differ by embarkation port.
- Fare is strongly right-skewed, with a small number of high-fare observations increasing the mean above the median.

## How to Run

### Google Colab

1. Upload the complete project folder to Google Drive or upload the notebook and dataset separately.
2. Open `notebook/Task_01_Data_Analysis.ipynb` in Google Colab.
3. If using the repository structure, keep `dataset/dataset.csv` one directory above the notebook folder.
4. Run the notebook from top to bottom.

### Local Jupyter

From the project root:

```bash
jupyter notebook
```

Open:

```text
notebook/Task_01_Data_Analysis.ipynb
```

The notebook loads:

```python
df = pd.read_csv('../dataset/dataset.csv')
```

## Repository Structure

```text
Task_01_AI_ML/
├── dataset/
│   └── dataset.csv
├── notebook/
│   ├── Task_01_Data_Analysis.ipynb
│   └── Task_01_Data_Analysis_executed.ipynb
├── images/
│   ├── visualization_01_histogram.png
│   ├── visualization_02_bar_chart.png
│   ├── visualization_03_pie_chart.png
│   ├── visualization_04_scatter_plot.png
│   ├── visualization_05_line_chart.png
│   ├── visualization_06_box_plot.png
│   ├── visualization_07_heatmap.png
│   ├── visualization_08_count_plot.png
│   ├── visualization_09_pair_plot.png
│   └── visualization_10_violin_plot.png
├── screenshots/
├── report/
│   └── Task_01_Report.pdf
└── README.md
```

## Author
Student Name: ____________________

## Note
This is an exploratory data analysis project. Correlation and observed group differences are interpreted as associations in the dataset and should not be treated as proof of causation.
