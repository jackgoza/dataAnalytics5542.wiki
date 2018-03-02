**LAB 3**
**Group: 3-1**
**Submitted By: Zeshan Ather, John Goza**
**Use the project data-set for Image   Classification/Object   Detection   Problem.   Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.**

**Data Set:**
                Our dataset is the basketball match short video. 
**Description:**
We first detected objects in the given input video using the SIFT feature. Then we add the identified object to our bounding box. When we completely identified all the objects from my input video. Then we extracted SIFT features only from the bounding box and created the label feature vector txt file. This file is our input data feature txt file. Our feature vector file looks like
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Feature%20vector.PNG)
 
I generated the extracted feature file for all my test images using SIFT and store them in .txt file format with different input class label.
 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/features%20generated.PNG)
Then I trained my models (Random forest, Naive Bayes, Decision Tree) for the classification of the test images with train feature txt file
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/all%20models.PNG)
 
**Fuzzy Classification:**
Then I test each model by giving the test feature txt file and calculate the accuracy with the help of confusion matrix


**Decision Tree:**
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Decision%20Tree%20C.PNG)
We tested our ball image feature.txt using Decision Tree. My fuzzy image classification calculates the distance from every three classes features set. And suggest the match with the class 0. With the help of confusion matrix, we calculate the accuracy of the model which is 100%. 
**Naive Bayes**
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Baive%20Biase.PNG)
We tested our classifier with the test feature txt file of the basketball. It calculates the value for all the three classes and suggests the match with the first one. We calculated the accuracy of the model from confusion matrix and it is 100%
**Random Forest:**
We again test our model with player txt feature file and it again calculates the value of all three classes and suggests the first one which is not correct. The accuracy is zero because our data set is too small.
https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Random%20Forest.PNG

Code Link: https://github.com/spexican924/dataAnalytics5542/tree/master/ICP6

**Android Application using Spark API/Clarifai API**
**Write an Android application  **
**1.Image classification/object detection using Clarifei API https://www.clarifai.com/api**
**2.Image classification (fuzzy) and object detection through the Spark API **

I downloaded the Clarifai API models from the Clarifai API GitHub repo. I used the general model I created the account and used the Clarifai generated the key that I used in my model.
 
I got my computer internal API
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/IP.PNG)
I installed my android virtual studio. And ran the Emulator. I wrote the java code for my android application for the Clarifie and spark e.g. activity
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/Activity.PNG)
 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/Screen%20Shot%202018-02-28%20at%208.08.39%20PM.png)

When need to select photo to make prediction about
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/Screen%20Shot%202018-02-28%20at%208.08.54%20PM.png) 

Image prediction 
 ![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/Screen%20Shot%202018-02-28%20at%208.17.03%20PM.png)

We used the basketball images that we extracted from video for our project we used spark APIs to classify the images on android virtual environment
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/Fizzy%20Classification%20data.PNG)
**Andriod App Files**
![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/app.PNG)

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/spark%20api.PNG)

![](https://github.com/spexican924/dataAnalytics5542/blob/master/Lab3/documentation/andriod%20app%20files.PNG)


Code Link: https://github.com/spexican924/dataAnalytics5542/tree/master/Lab3/source