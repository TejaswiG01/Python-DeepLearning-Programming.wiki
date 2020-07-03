# Keras for Deep Learning Research
## Objective:
The goal of this ICP is to understand the basics of Deep Learning Programming and to complete the following :
Programming with Keras and Tensorflow

## Technologies and Softwares Used:
Google Collab 
Python3.7

## Assignment:
### Program 1: Use the use case in the class to Add more Dense layers to the existing code and check how the accuracy changes.

**Code:**
* In this program, I have added a few hidden layers and tried testing it with the Relu activation function.The Relu activation function is a piecewise linear function that will output the input directly if is positive, otherwise, it will output zero. 
* Initially with one hidden layer, the accuracy was around 56%. But after adding hidden layers the accuracy got decreased to 53% as shown in the output below.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP1/Screenshots/1.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP1/Screenshots/output1.PNG)

### Program 2: Change the data source to Breast Cancer dataset and make required changes. Normalize the data before feeding the data to the model and check how the normalization change your accuracy.
**Code:**
* In this program, we first create features and target for the given dataset.Here as the target label is either 'M' or 'B', so we replacing them with '1' and '0'.
* We then call the StandardScalar() to scale and transform the train data  to normalize the data.
* Then we call the sequential class to create models and add all the dense layers required.
* Here we create first hidden layer with input of 30 dimensions, 20 neurons and activation function 'Relu' and the output layer has one neuron.
* Finally the whole model is fit and evaluated.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP1/Screenshots/2_3.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP1/Screenshots/output2.PNG)


