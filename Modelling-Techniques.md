# Modelling Techniques

For this project, we used modelling techniques Logistic Regression, Random Forests, and Gradient Boosting to determine how an individual's lifestyle choices affect their risk of diabetes. Since our target variable, Diabetes_binary, has only two possible outcomes (0 and 1), this constitutes a classification problem wherein our models used feature values to predict scores converted into categorical predictions by our choice of threshold. We used log loss, false negative and positive rates, and the area under the ROC curve as metrics to evaluate our models.

- Our first models used logistic regression because it serves as a simple and standard baseline model for a classification problem. Such models are generally better than tree-based models for interpretability, but our goal in this project was performance, making this not a good reason to prefer the regression model. In addition to this, moderate correlations between our predictors (four with |r| over 0.4 and several others over 0.2) weaken the interpretability of the model coefficients. We fit an initial model and then dropped the predictors with large p-values to obtain a final model.

<img width="600" height="931" alt="image" src="https://github.com/user-attachments/assets/81c6b239-0a9f-4295-be5d-37f2c3ad52a1" />


- Because biological systems involve a lot of non-linear effects and interactions that regression cannot readily account for, we chose tree-based methods for our second and third methods. The second model was a Random Forest, and the third used Gradient Boosting. Although GBMs tend to achieve better results than random forests with proper tuning, we still included the latter because they are less likely to over-fit and perform well even without ideal hyper-parameter choices. For both models we ran a grid search with three-fold cross-validation to determine the best hyper-parameters before evaluating our final models on the test set.

<img width="723" height="877" alt="image" src="https://github.com/user-attachments/assets/e4bae20c-c1df-4b70-bf04-7bcb023754b3" />

<img width="696" height="886" alt="image" src="https://github.com/user-attachments/assets/4c5126bd-321e-44f8-9715-5aa769c8c6c2" />
