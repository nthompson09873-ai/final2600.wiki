# Dataset Overview

For this project, we used the [CDC Diabetes Health Indicators](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators.) dataset, obtained through the UCI Machine Learning Repository. This dataset contains roughly two hundred and fifty thousand observations and 21 predictor variables covering a wide variety of lifestyle choices. 

Each observation represents an individual survey respondent. Some of the variables provided include blood pressure, cholesterol, BMI, smoking history, physical activity, general health, age, education, and income. Using these variables we predicted the value of Diabetes, a binary target variable, to determine whether an individual falls into the no-diabetes or diabetes category.

Before creating any models we divided the dataset into a 90/10 split of training and test sets. When splitting we stratified our dataset to maintain the original percentage of our target variable across both sets. Thankfully the dataset was already cleaned and prepared for analysis by UCI before we began modeling, so no further pre-processing steps were required.