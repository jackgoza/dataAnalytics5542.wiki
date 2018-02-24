**Use the video keyframes from a previous assignment for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.**

As our project is related to basketball game analysis
First, I used the basketball video to extract the feature from that video. From the extracted feature I created the feature.txt file. Then I upload three random basketball image to see if there is any match for these image with the  basketball video image
Extracted feature look like 
![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Feature%20vector.PNG)

I extracted the features from the images that I want to compare.I copied my video extracted feature file feature.txt to my image classification output folder.
Then I ran my three models on the test images in which we compare the features. Accuracy of each model is calculated with the help of confusion matrix

**Decision Tree** Accuracy is 100 percent 

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Decision%20Tree%20C.PNG)

**Naive Bayes**

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Baive%20Biase.PNG)

**Random Forest **

![](https://github.com/spexican924/dataAnalytics5542/blob/master/ICP6/Documentation/Random%20Forest.PNG)

Feature Extraction code link:
https://github.com/spexican924/dataAnalytics5542/tree/master/ICP6/FeatureExtraction/src/main/java

Image Classification code Link:
https://github.com/spexican924/dataAnalytics5542/tree/master/ICP6/ImageClassification/src/main/scala

