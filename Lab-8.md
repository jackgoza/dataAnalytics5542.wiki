**Write a TensorFlow program for the following Task. Implement SoftMax Classification for MNIST Dataset and report its accuracy. Show the tensor board for the task.Include the following in your wiki page**
**DataSet**

The database I used is the MUNIST database. The MUNIST database has commonly used a database for the training. The database contains handwritten digits
The size of each image is 28*28 which is straightened to a one-dimensional array of size 784. One-hot the word I used while reading the data refers to a group of bits among which the legal combination of the values is only those with a single high (1) and Low (0) bits.

**Model:**
Then I applied the softmax linear regression model. The accuracy of the model on the testing dataset is about 91%.
As I am feeding the data to get the cross-entropy and histogram graph through the Tensorboard 
The structure of the model looks like
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP8/Documentation/Main%20graph.png)

**Cross-Entropy:**
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP8/Documentation/cross%20entropy.png)

As we can see the loss of the model decreases as we train our model more

**Histograms:**
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP8/Documentation/histograms.png)

Code Link:
https://github.com/spexican924/dataAnalytics5542/tree/master/ICP8/source

**Compare the Logistic and Softmax Regression**
logistic regression is for binary classification and softmax regression for the multi-class problem
You can map an input of size d to a single output k times, or map an input of size d to k outputs a single time. However, multiple logistic regression models are confusing and perform poorer in practice. This is because most libraries (TensorFlow, Caffe, Theano) are implemented in low level compiled languages and are highly optimized. Since managing the multiple logistic regression models is likely handled at a higher level, it should be avoided.

**Explain placeholders and feed_dict.**
A **placeholder** is simply a variable that we will assign data to at a later date. It allows us to create our operations and build our computation graph, without needing the data. In TensorFlow terminology, we then feed data into the graph through these placeholders
feed data through the feed_dict argument to a run() or eval() call that initiates computation
TensorFlow's feed mechanism lets you inject data into any Tensor in a computation graph. A python computation can thus feed data directly into the graph.