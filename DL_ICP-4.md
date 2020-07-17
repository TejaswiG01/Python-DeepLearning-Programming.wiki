# Image Classification with CNN
## Objective:
The goal of this ICP is to get a a basic understanding of the working of CNN and perform Training and Evaluation of model.

## Technology and Software Used:
* Google Collab
* Python3.7

## Assignment:
### Program 1: Follow the instructions and then report how the performance changed.

**Code:**

Initially for the given source code, we read the cifar10 data and then split the data into train and test datasets. We then normalize the data and change the categorical data to numerical data. Then initialization of the model is done followed by compiling it, fitting it and evaluating the model.
The output is as shown below.

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/1a_op.PNG)

Now as for the assignment, another model is created to which additional layers are added:
* Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3
* Dropout layer 0.2
* Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3
* MaxPooling2D layer of pool size (2,2)
* Flatting the layer
* 1024 neurons in the dense layer, activation: Relu and dropout of 0.2
* 512 neurons in the dense layer, activation: Relu and dropout of 0.2
* output layer of activation function softmax to generate the predicted outputs.

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/1c.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/1d.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/1b_op.PNG)

After adding the layers, the accuracy have reduced by approximately 4%. It can be deduced that, with addition of extra layers which map different features, the complexity of model increases, that reduces the accuracy.


### Program 2: Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/2.PNG)
For this, we are using predict_classes() to preditct the test image that is passed and we run a a loop to take 4 test images and print their prediction.

### Program 3: Visualize Loss and Accuracy using the history object

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/3.PNG)

### Bonus: Program the question 2 using the saved model (.h5 model)

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/1e.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP4/Screenshots/4.PNG)

Here, firstly we save the model from question1 as shown. Then we repeat the steps from the program 2 to get the required predicted output.






