Our results with respect to our chosen metrics of log loss and ROC area are as follows:
<img width="634" height="235" alt="model_comparison" src="https://github.com/user-attachments/assets/647889a0-aad0-44e8-ae0f-d9b3aa8b7256" />

All three models performed similarly with a range in the log loss of ~0.009 and in the ROC area of ~0.01. The tree-based methods were able to beat the regression model, but not by much, and they performed similarly to each other, with only a slight edge in favor of the GBM, which thus comes out as the preferred model. The small differences in performance suggest that there is little room to improve the models because of irreducible error arising from the coarseness of survey data.
The other metrics we considered were the false positive and negative rates. Since a false negative has the potential to cause significant harm, while a false positive does not, the default threshold of 0.5 corresponding to a high false negative rate was not suitable for our problem. We created the following graph in order to determine a good threshold:
<img width="978" height="551" alt="fnr_fpr_vs_threshold" src="https://github.com/user-attachments/assets/e36cb699-f702-415c-b1f1-24f39aba36dc" />

Aiming for a false negative rate between 0.1 and 0.2, we chose a decision threshold of 0.10 at which to compare the confusion tables of our models. The confusion tables for our three models and a baseline are shown below:
<img width="940" height="887" alt="confusion_tables" src="https://github.com/user-attachments/assets/0c0c3785-da4d-4049-a400-7974ff831797" />

It is apparent that all three models out-performed the baseline of always predicting that an individual did not have diabetes. At this threshold the random forest had the lowest FNR but the highest FPR of the three. Rather than 0.1 being an optimal threshold, it serves merely as a point of comparison, with the lower log loss of the GBM remaining the more important metric.