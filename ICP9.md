**Write a Tensor Flow program for the following Task.Implement CNN model for the given MNIST data.**
Dataset:
The database I used is the MUNIST database. The MUNIST database has commonly used a database for the training. The database contains handwritten digits The size of each image is 28*28 which is straightened to a one-dimensional array of size 784. One-hot the word I used while reading the data refers to a group of bits among which the legal combination of the values is only those with a single high (1) and Low (0) bits
.
Code: https://github.com/spexican924/dataAnalytics5542/tree/master/ICP9/MNIST_CNN/MNIST_CNN
**1.Train CNN model using different optimizers and compare their results.**

We tried our model with  Adam optimizer and AdaGrad optimizer. We observe that adaGrad optimizer with 0.01 learning rate works well and accuracy is much more as compared to another one
With filter size 32,64,1024
AdaGrad
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP9/MNIST_CNN/Documentation/CNN1ada.png)
Adamoptimizer
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP9/MNIST_CNN/Documentation/CNN1adam.png)

With a filter size of 16,36,128

AdaGrad:
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP9/MNIST_CNN/Documentation/CNN2ada.png)

Adamoptimizer:
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP9/MNIST_CNN/Documentation/CNN2Adam.png)

**2.Change the configuration of the CNN model. Use filter size 16,36 and 128. Report the results.3.Show the tensor board of the tasks.**
We changer our filter size to 16,36,128. and we see quite an improvement in the accuracy of the both of our optimizer. We can see in the comparison chat how much there is an improvement in the accuracy
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP9/MNIST_CNN/Documentation/training_accuracy.png)

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP9/MNIST_CNN/Documentation/Comparision.PNG)
