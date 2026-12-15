# Dataset Overview

For this project, we used the [CDC Diabetes Health Indicators](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators.) dataset, obtained through the UCI Machine Learning Repository. This dataset contains roughly two hundred and fifty thousand observations and 21 predictor variables covering a wide varatiy of lifestyle choices. 

Each observation represents an individual survey respondent. Some of the variables provided include blood pressure, cholesterol, BMI, smoking history, physical activity, general health, age, education, and income. Using these varible we can predict the value of Diabetes Binary to determine whether an individual falls into the no-diabetes or diabetes category. Since our target variable is binary (0 and 1). 

During our modeling we divided the dataset into a 90/10 split of training and testing sets. Next we stratified our datasets in order to maintain the proper percentage of our target varible across both sets. Thankfully the dataset was already cleaned and prepared for analysis by the surveyors before we began modeling, so any further pre-processing steps were not required.