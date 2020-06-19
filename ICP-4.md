# Machine Learning with Scikit-Learn
## Objective:
The goal of this ICP is to:
1) To understand and work with classification algorithms
2) Work with Scikit Learn
3) Grasp an overall understanding of different Machine Learning algorithms and techniques.

## Technologies and Softwares Used:
Pycharm
Python3.7

## Assignment:
### Program 1:  Finding the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class. Do you think we should keep this feature?

**Code:**
* In this program, first we load the data set with the pandas library and then find the correlation between the required columns using the .corr() function.
* The output result shows a positive correlation depicting that both the quantaties are dependent on each other and change in the same direction.It is important to quantify the degree to which variables in the dataset are dependent upon each other which can help the data to meet the expectations of machine learning algorithms.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP4/Screenshots/Titanic_usecase.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP4/Screenshots/Titanic_output.PNG)

### Program 2: Implement Naïve Bayes method using scikit-learn library dataset: https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd. Use train_test_split to create training and testing part Evaluate the model on testing part using score and classification report. 

**Code:**
* In this program, we firstly load the dataset using the read method of pandas.
* Next we Split the data into Training sets and Testing sets using the train_test_split function of scikit-learn.
* Then we call the naive bayes classifier model and training it with the train sets using the fit method.
* Once the model is trained, we make predictions using the predict method on the model.
* Then we evaluate the model by calculating the accuracy score.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP4/Screenshots/naive_bayes.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP4/Screenshots/naive_output.PNG)

### Program 3: Implement linear SVM method using scikit library Use the same dataset above. Use train_test_split to create training and testing part. Evaluate the model on testing part using score.

**Code:**
* This is almost similar to the previous program but the only difference is that we import SVC instead of GaussianNB packages in the program.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP4/Screenshots/svm.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP4/Screenshots/svm_output.PNG)

**Which algorithm you got better accuracy? Can you justify why?**
Comparing the accuracy score, the naïve bayes classifier has a much higher score as compared to SVM hence in this scenario NB classifier is a better algorithm for this data set. 

## YouTube Video:
https://youtu.be/WhemrHnVQm8

