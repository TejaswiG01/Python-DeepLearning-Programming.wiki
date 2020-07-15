# Word Embedding
## Objective:
The goal of this ICP is to perform the following:
* Work with Embedding layer in Keras
* Analysis on the Imdb and 20news datasets

## Technology and Software Used:
* Google Collab
* Python3.7

## Assignment:
### Program 1: In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.

**Code:**
The 3 mistakes in the code given are:
* Input dimensions or input_dim haven't been defined in the code which should be same as number of columns of the X_train after performing train test split, which is 2000.
* The neurons in the output layer should be 3 as there are three classes (pos, neg, unsup) in the target column(label) of dataset.
* The activation function in the output layer should be softmax as it works best for the multi class classification because the number of classes we have is three here.

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/1.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/1_op.PNG)

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/1_op2.PNG)



### Program 2: Add embedding layer to the model, did you experience any improvement?

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/2.PNG)

For this, to the given source code, we first prepare the data for embedding layer by tokenizing it and calling the pads_sequence class. We then encode the target column using labelEncoder() and then split the data into train and test based on the data prepared from the above steps. Next we add the embedding layer. After the embedded layer, we use flatten to get a compatible dense layer as the output of an embbedding layer is a two dimensional output

![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/2b.PNG)

From the two graphs, it is observed that the performance has decreased comparatively.

### Program 3: Apply the code on 20_newsgroup data set we worked in the previous classes

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/3.PNG)

We follow the same procedure as we did for the previous program, except that here we are using 20newsgroup data and the change the output neurons to 20.

**Output:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/3_op.PNG)

### Bonus: Plot the loss and accuracy using history object and Predict over one sample of data and check what will be the prediction for that.

**Code:**
![](https://github.com/TejaswiG01/Python-DeepLearning-Programming/blob/master/DL_ICP3/Screenshots/4.PNG)








