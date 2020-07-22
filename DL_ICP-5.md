# Sentimental Analysis using LSTM Network
## Objective:
The goal of this ICP is to get a a basic understanding of the working of LSTM and different types of RNN and perform Sentimental Analysis for the given source code.

## Technology and Software Used:
* Google Collab
* Python3.7

## Assignment:
### Program 1: Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

**Code:**

* Initially for the given source code, we read the data and then take the only the necessary columns - text and sentiment . 
* We then normalize the data by making all the characters in the text to lowercase and eliminate all the special characters besides alphabets and digits and then replace retweets with null. Then we apply tokenization with max_ features = 2000 followed by fiting it on the normalized data, converting to sequence and then apply sequence padding to it.
* Next we create sequential model where we add the Embedding layer of 128 neurons with input length as total no. of features, the lstm layer with 196 neurons and dropout and recurrent dropout as 20 %. The output later has 3 neurons as there are 3 labels and we use the SoftMax activation function. For loss function we use categorical crossentropy as there are more that two classes. 
* Next to convert the data to numerical we call the label Encoding class and pass it to to_categorical() whose output is one_hot encoding. Then we sample the data, fit and save the model and then evaluate the loss and accuracy of the model.
* To the saved model, we use the saved model to predict on new text data.
* Integer encoding: 0 - Negative, 1 - Neutral, 2 - Positive. So the resulting output we get is POSITIVE. 

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/1a.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/1b.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/1c.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/1d.PNG)



### Program 2: Apply GridSearchCV on the source code provided in the class

**Code:**
* Gridsearch CV generally auto-tunes the hyper parameters and gives the result which combination of hyperparameters has given best accuracy.
* For performing classification, we use Keras Classifier and we pass that model as a parameter for GridSearchCV().
* We have taken 2 hyperparameters, namely batch size and epochs for param_grid.
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/2a.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/2b.PNG)

### Program 3: Apply the code on spam data set available in the source code (text classification on the spam.csv data set)

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/3a.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/3b.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/3c.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/3d.PNG)


### Bonus: Visualize Loss and Accuracy 

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/4a.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP5/Screenshots/4b.PNG)









