**TASK**: Write a TensorFlow program for the following Task. a. Implement linear regression for your project dataset b. Plot training cost using Matplotlib in python. c. Implement cross-validation (Optional) d. Implement SoftMax Classification for your project Dataset. Report accuracy. e. Visualizations (Tensor Board): training and testing both.

**Zeshan Ather and Jack Goza**

**Team 3-2**

**DATASET**

For this lab we utilized our project dataset v2 which featured an assortment of still images curated from youtube videos about basketball. Data was grouped into five categories. 
[Link to Project Dataset](https://github.com/spexican924/dataAnalytics5542/tree/master/Project/source/data)


**APPROACH**

The approach for this lab required a two part strategy: 1) implement the algorithms requested upon the existing, valid MNIST standard data set, and 2) convert the project dataset into proper ubyte.gzip format for ingestion and inclusion in future runs. The second part was absolutely the hardest. Some progress was made using the excellent [JPG-PNG-to-MNIST](https://github.com/gskielian/JPG-PNG-to-MNIST-NN-Format) library, but ultimately data was collected and prepared by group for project and cross-utilized for this lab.


**RESULTS**

Once the data was compiled into the required format, we built and tested a linear regression model on it. This code had to be run from command line due to pycharm permissions. We implemented cross validation in the linear regression code, which led to very high accuracy.

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab4/documentation/Screenshot%20from%202018-03-22%2019-45-56.png)

Then, a softmax data model was trained using the provided code.

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab4/documentation/Screenshot%20from%202018-03-21%2020-34-13.png)

We then ran tests against our created model and were able to achieve a 72% accuracy rate.

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab4/documentation/Screenshot%20from%202018-03-22%2019-52-56.png)

Finally, we used matplotlib to plot the cost and accuracy from training the linear regression model.

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab4/documentation/Screenshot%20from%202018-03-22%2019-45-08.png)

Tensorboards for the lab can be found [here](https://github.com/spexican924/dataAnalytics5542/tree/master/Lab4/documentation)