Group: 3-1

**Contributors:** Jack Goza (3), Zeshan Ather (1)


**Q1: Video Annotation:**
**Objective:**
Our goal is to take three different videos related to our project and then using image library convert the video into the frames and then using then using Clarifai API, select the keyframes from the videos and apply Annotation.
**Input:**
As our project is related to basketball. We used three different basketball videos.
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/input.PNG)
Steps & Output:
**Firstly**, we input three different basketball videos to extract frames from them
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/frames.PNG)
**Secondly**, we detect the key images from the frames using open img library
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/main%20frame.PNG)
**Thirdly**, we apply annotation on the keyframes
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/annotation.PNG)

**Configurations:**
Getting the clarifai API key
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/clarifai.PNG)
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/get%20key.PNG)
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/clarifai%20key.PNG)

**Code Link:**
https://github.com/spexican924/dataAnalytics5542/tree/master/Lab2/source/clarifi

**Q2: Classify the images collected from videos or dataset (for your project) using the below classification algorithms**
**Objective:**
The objective of this question is to apply different models to classify the images and then build the confusion matrix to check the accuracy of the models
We applied four different models
	Decision Tree
	Naïve Bayes
	Random forest
**Input:**
Our input data are the images.
**Output:**
**Naïve Bayes:**
Parameters we used for the naïve Bayes model ar 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/naive%20bayes%20parameters.PNG)

**Confusion Matrix:**
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/naivebayes.png)
Test Error rate is 0.38 which is not that much large
**Random forest:**
For the random forest, the number classes I gave are 10. I split my data into 70% for the model training and 30% to test my model.
The parameters for my model are
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/random%20forest.PNG)
**Confusion Matrix:**
 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/randomforest1.png) 
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/raondomforest2.png)
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/lastrandomforest.png)

**Decision Tree:**
The parameters we used for our decision tree model are 
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/decision%20tree%20parameters.PNG)

**Confusion Matrix:**
 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab2/documentation/decisionTree.png)
For decision tree model our test error is zero

Code Link:
https://github.com/spexican924/dataAnalytics5542/tree/master/Lab2/source/classification/src/main/scala
