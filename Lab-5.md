**Lab 5**
**Zeshan Ather 1**
**Jack Goza 3**

**Data Set:**
**Features: **
The feature vector that we used for this project is
1.	Dunks
2.	Free throws
3.	Tapping
4.	Shooting

Data Sources
Our data source is different high deficiency basketball videos. We collected some videos and then generated frames from each video. We also collected some long videos trim that video to extract specific data frames for the training of our model

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/1.jpg)  
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/2.jpg)

Data Specification: Amount, Format, Training/Testing data, etc
We are using 4 categories of the data which are dunks, free throws, tapping and shooting. Each category contains 50 main frame images
we are first converting .png image dataset into MNIST data format which are gray scale images. The common parameters for the model are 
•	MNIST validation size is 40
•	Epochs: 500

Use CNN for your project dataset:
Parameters setting:
1.	weight variable and bias variable are 0.1 and 0.1
2.	The Optimizer we use is: AdamOptimizer(1e-4)
3.	Filter size is: 32-64-1024
4.	Running Time: 64.0976209640503 seconds
5.	Train Accuracy: 0.888889
Changing epochs
We can see the results; the training accuracy always is 1 after step100. So, we changed epoch to 100 and see what happen.
1.	Running Time: 15.982191562652588 seconds
2.	Accuracy: 0.833333

Use Inception Model on your dataset
Parameters:
Training steps: 200
Learning rate=0.01
Test data percentage=10%
Validation data percentage=10%
Train Batch size=100
Validation Batch size=100
Eval. step interval=10

The data set for this model are simple .png images. We input our four-category distributed dataset with labels to the inception model. This will generate the histograms for the testing purpose.
 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/image%20net.PNG) 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/histogram.PNG)


The training accuracy of mode is 99% the test accuracy of the model is 95%. When we run the graphs on the tensor board we can see the accuracy and histogram distribution graph.

 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/scalars.png)


![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/histograms.png)

 



Use FLASK for creating Web Application for your dataset
Dataset for this model is also same having four categories of the images. 
We trianed our model with the image dataset. Then create a html file with test image paths. We run the model on the flask framework and make the predictions the test images.
 
Output:
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/flaskWterminal.png)
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/Screenshot%20from%202018-04-04%2021-08-35.png)

Result Chart:

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab5/screenshots/result.PNG)

