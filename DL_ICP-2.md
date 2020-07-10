# Neural Networks
## Objective:
The goal of this ICP is to understand the basics of working with Neural Networks, Activation Functions, Loss Functions and to work on the given Mnist  dataset imported from Keras.

## Technologies and Softwares Used:
Google Colab
Python3.7

## Assignment:
### Program 1: Using the history object in the source code, plot the loss and accuracy for both training data and validation data

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/1_b.PNG)

* Firstly in the program, We specify the training configuration as optimizer, we are using 'rmsprop', for loss function we are using 'categorical crossentropy' to minimize and metrics accuracy to monitor in the compile method and train the model by calling fit method by slicing the data into batches of size "batch_size", and repeatedly iterating over the entire dataset for a given number of epochs and using test data for the validation data.
* RMSprop is a gradient based optimization technique used in training neural networks. Categorical crossentropy is a loss function that is used for single label categorization. This is when only one category is applicable for each data point.
* After evaluating the model, using the below code and the variables, loss and val_loss, loss graph is plotted and with the variables accuracy and val_accuracy, the accuracy plot is plotted.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/1.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/1a_output.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/1b_output.PNG)

### Program 2: Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data.

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/2.PNG)

* Using the predict_classes function, I have predicted the target label and in the following code I have shown the 20th test image.

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/2_output.PNG)

### Program 3: We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/3.PNG)

* I have added 4 more hidden layers with 512 neurons each. 
* The Relu activation function is responsible for transforming the summed weighted input from the node into the activation of the node or output for that input.
* The tanh function is nonlinear in nature, so we can stack layers and it is bound to the range (-1, 1). 
* The sigmoid function takes any range real number and returns the output value which falls in the range of 0 to 1 and the output value is expected to be in the range of -1 to 1. The sigmoid function produces an “S” shaped curve. 
* The Softmax function is used for prediction in multi-class models where it returns probabilities of each class in a group of different classes, with the target class having the highest probability. 
* From the output below, it can be inferred that the performance is decreasing, as the loss increases and accuracy decreases and this maybe a result of overfitting the dataset with more layers leading to decrease in performance.

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/3a_output.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/3b_output.PNG)

### Program 4: Run the same code without scaling the images, how the accuracy changes?
**Output:**

* without scaling, it is observed that the loss has increased and the accuracy decreased as well. This step is performed without adding additional hidden layers to the source code. 
![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/4a_output.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/DL_ICP2/Screenshots/4b_output.PNG)


