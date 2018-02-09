**We have a test dataset of 10 records with expected outcomes and a set of predictions. Calculate the Confusion Matrix for the below data(using code)**

We define the predicted matrix. Our Confusion matrix function will Create the confusion matrix which is the count the true positive and false positive value, True negative, false negative values

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP4/documentation/Screenshot%20from%202018-02-08%2020-53-13.png)

our output looks like

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP4/documentation/Screenshot%20from%202018-02-08%2020-54-02.png)

On the basis of TP and TN value, we can calculate the accuracy, precision, recall, TPR, TNR etc.

Accuracy: Overall, how often is the classifier correct? (TP+TN)/total 

Miss-classification Rate: Overall, how often is it wrong? o(FP+FN)/total equivalent to 1 minus Accuracy also known as "Error Rate"

True Positive Rate: When it's actually yes, how often does it predict yes? TP/actual yes also known as "Sensitivity" or "Recall"

False Positive Rate: When it's actually no, how often does it predict yes? FP/actual no 

Specificity: When it's actually no, how often does it predict no? TN/actual no equivalent to 1 minus False Positive Rate

Precision: When it predicts yes, how often is it correct? TP/predicted yes 

Prevalence: How often does the yes condition actually occur in our sample? actual yes/total 

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP4/documentation/Screenshot%20from%202018-02-08%2020-54-03.PNG)

Code:
https://github.com/spexican924/dataAnalytics5542/blob/master/ICP4/source/src/main/scala/ConfusionMatrix.scala
