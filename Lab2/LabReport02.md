# Title: Titanic Dataset Exploratory Data Analysis and Preprocessing

## Objectives

- To load and explore the Titanic dataset using the Pandas library.
- To understand the structure, dimensions, and data types of the dataset.
- To identify missing values, duplicate records, and unique values.
- To perform data cleaning and preprocessing techniques.
- To visualize different patterns and relationships in the dataset.

## Requirements

The notebook uses Python with Pandas, scikit-learn, Matplotlib, and Seaborn. Install `kagglehub[pandas-datasets]` to load the dataset; the notebook also uses Google Colab's interactive Sheets integration in one cell. Access to the Kaggle dataset and an internet connection may be needed when loading it.

## Theory

Exploratory Data Analysis (EDA) is the process of examining and understanding a dataset using statistical methods and graphical representations. It helps identify patterns, relationships, missing values, and inconsistencies in the data before performing further analysis.

In this experiment, the Titanic dataset is used to perform various data analysis and preprocessing techniques using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn.

Data preprocessing is an important step in data analysis that involves cleaning and transforming raw data into a suitable format. Missing numerical values can be replaced using the mean or median, while missing categorical values can be filled using the mode. Duplicate records can also be identified and handled to improve data quality.

Encoding is used to convert categorical data into numerical form so that it can be processed by machine learning algorithms. Similarly, feature scaling transforms numerical values into a common scale. Standardization adjusts data based on its mean and standard deviation, whereas Min-Max scaling converts values into a specified range.

The Interquartile Range (IQR) method is used to identify and filter outliers in a dataset. It determines unusual values by examining the spread of data between the first and third quartiles.

Data visualization techniques such as bar charts, histograms, and heatmaps help understand relationships between different variables. In this experiment, these techniques are used to explore survival patterns based on passenger gender, class, age, and fare.

## Conclusion

From this experiment, we learned how to perform Exploratory Data Analysis and preprocessing using the Titanic dataset. We explored the dataset using Pandas, identified missing values and duplicate records, and applied different data cleaning techniques. We also performed categorical encoding, feature scaling, and outlier detection using the IQR method. Furthermore, we used different visualization techniques to understand the relationships between passenger characteristics and survival rates. Finally, we learned how to export and reload the cleaned dataset. Overall, this experiment provided practical knowledge of data analysis and preprocessing techniques using Python.
