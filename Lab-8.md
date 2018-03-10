**Write a TensorFlow program for the following Task. Implement SoftMax Classification for MNIST Dataset and report its accuracy. Show the tensor board for the task.Include the following in your wiki page**



**Compare the Logistic and Softmax Regression**
logistic regression is for binary classification and softmax regression for the multi-class problem
You can map an input of size d to a single output k times, or map an input of size d to k outputs a single time. However, multiple logistic regression models are confusing and perform poorer in practice. This is because most libraries (TensorFlow, Caffe, Theano) are implemented in low level compiled languages and are highly optimized. Since managing the multiple logistic regression models is likely handled at a higher level, it should be avoided.

**Explain placeholders and feed_dict.**
A **placeholder** is simply a variable that we will assign data to at a later date. It allows us to create our operations and build our computation graph, without needing the data. In TensorFlow terminology, we then feed data into the graph through these placeholders
feed data through the feed_dict argument to a run() or eval() call that initiates computation
TensorFlow's feed mechanism lets you inject data into any Tensor in a computation graph. A python computation can thus feed data directly into the graph.