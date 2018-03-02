**Write a TensorFlow program for the following Task.Implement Linear Regression for the given data**
**and report its**
**a.Training cost**
**b.Testing cost**
**c.Absolute Mean Square Loss Difference.**

**Data Set:**
We generated data set using the linspace function. The define output using the linear equation and set up the parameters of B0 and B1. We feed this data to our linear regression model and calculated the test and training loss. We used the gradientdecentoptimizer.

**Without Noise:**
Training cost for our model is almost zero test error is 5.3. Root mean square error is also same

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP7/documentation/withoutNoise.png)

With Noise:
We added some noise in our input data using the random function.Then training our model with the noisy data.
Training error is almost 0 and testing cost is 4.2. The mean square error is also 4.29

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP7/documentation/withNoise.png)

Code Link:https://github.com/spexican924/dataAnalytics5542/tree/master/ICP7/source