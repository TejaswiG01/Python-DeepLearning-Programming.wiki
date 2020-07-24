# Autoencoder
## Objective:
The goal of this ICP is to get a basic understanding of the working with simple and stacked autoencoders.

## Technology and Software Used:
* Google Collab
* Python3.7

## Assignment:
### Program 1: Add one more hidden layer to autoencoder

**Code:**
* Initially for the given source code, create the autoencoder model. 
* We then add one more hidden layer with relu activation function, one to the side of encoder and one to the side of decoder.
* We compile the autoencoder model and create the train test data and split it.
* We finally compile the model with validation data x_test and epochs 5 batch size 256. 

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/1c.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/1d.PNG)

### Program 2: Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

**Code:**
* From the above program we use the autoencoder model to predict the data on the test data.
* Ploted the original and the reconstructed images

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/2a.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/2b.PNG)

### Program 3: Repeat the question 2 on the denoisening autoencoder

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/3a.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/3b.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/3c.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/3d.PNG)

### Program 4: Plot loss and accuracy using the history object

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/4.PNG)

### Bonus: Visualize the compressed version of the input data in the middle layer

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP6/Screenshots/5.PNG)


