**Train the given dataset(given in source code) for 100 iterations using the inception model and report accuracy. Provide TensorBoardvisualizations for Training, weights, loss etc. and validation.**

Dataset: Our dataset contains three types of images
1 Roses
2 Sunflowers
3 Tulips
To train the model we provide the input image data to last layer or bottleneck layer. We train our model over 100 iterations We can see the accuracy of the model over 100 iterations which is 92.1%
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP10/Documentation/accuracy.PNG)

We calculate the score for each class and we can see prediction about rose are more accurate
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP10/Documentation/score.PNG)

Graph of the model is 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP10/Documentation/Graph.PNG)

We can see the comparison of the accuracy of train and validation dataset on the tensorboard graph that is almost equal.
The loss for train data is more less that validation data
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP10/Documentation/scaler%20accuracy.PNG)

Code: https://github.com/spexican924/dataAnalytics5542/tree/master/ICP10/CS5542-Tutorial5B-SourceCode/CS5542-Tutorial5B-SourceCode-RetrainInceptionFinalLayer/RetrainInceptionFinalLayer