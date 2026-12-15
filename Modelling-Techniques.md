# Modelling Techniques

For this project, we used modelling techniques Logistic Regression, Random Forests, and Gradient Boosting to determine how an individual's lifestyle choices affect their risk of diabetes. Since our target variable, Diabetes_binary, has only two possible outcomes (0 and 1), this constitutes a classification problem wherein our models used feature values to predict scores converted into categorical predictions by our choice of threshold.

- Logistic regression was our first response to determining how each change relates to the outcome of diabetes_binary. Using this specific model allowed us to make use of the 21 predictor variable available while also being the simplest way we could approach this problem.

- Because biological systems involve a lot of non-linear effects and interactions that regression cannot readily account for, we chose tree-based methods for our second and third methods. The second model was a Random Forest, and the third used Gradient Boosting. Although GBMs tend to achieve better results than random forests with proper tuning, we still included the latter because they are less likely to over-fit and perform well even without ideal hyper-parameter choices. For both models we ran a grid search to determine the best hyper-parameters.

