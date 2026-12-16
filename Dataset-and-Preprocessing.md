# Dataset Overview

For this project, we used the [CDC Diabetes Health Indicators](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators.) dataset, obtained through the UCI Machine Learning Repository, created via phone survey in 2015. This dataset contains roughly two hundred and fifty thousand observations and twenty-one predictor variables covering a wide variety of lifestyle choices. About fourteen percent of the observations were positive (1 for Diabetes_binary). The sample skews slightly older and more female than the US adult population in 2014 but was similar in income, as found by the following code snippet:

<img width="1231" height="687" alt="image" src="https://github.com/user-attachments/assets/ccd10423-0aa4-44c5-b0fc-1356ab6cae44" />


Each observation represents an individual survey respondent. Some of the variables provided include blood pressure, cholesterol, BMI, smoking history, physical activity, general health, age, education, and income. Using these variables we predicted the value of Diabetes, a binary target variable, to determine whether an individual falls into the no-diabetes or diabetes category.

Before creating any models we divided the dataset into a 90/10 split of training and test sets. When splitting we stratified our dataset to maintain the original percentage of our target variable across both sets. Thankfully the dataset was already cleaned and prepared for analysis by UCI before we began modeling, so no further pre-processing steps were required.

<img width="1317" height="51" alt="image" src="https://github.com/user-attachments/assets/ca35d519-84cd-4a97-b13f-b5f7e831def9" />
