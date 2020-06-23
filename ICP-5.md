# Machine Learning with Scikit-Learn
## Objective:
The goal of this ICP is to understand the Regression Models and to work with following techniques:
1) Linear Regression
2) Multiple Regression
## Technologies and Softwares Used:

Pycharm
Python3.7

## Assignment:
### Program 1: Delete all the outlier data for the GarageArea Field. For this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

**Code:**
* In this program, first we read the data set with the pandas library and use the matplotlib to display the scatter plot for data with GarageArea on X axis and SalePrice on Y axis.
* Then we find the z-score, which is the signed fractional number of standard deviations by which the value of an observation or data point is above the mean value of what is being observed or measured.
* Using this score, we filter the standard data from the train data and plot it on the scatter graph with Green.
* So, all the red plots are the outlier data.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP5/Screenshots/Q1.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP5/Screenshots/Output1.png)

### Program 2: Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label. Evaluate the model using RMSE and R2 score. You need to delete the null values in the data set and find the top 3 most correlated features to the target label(quality).

**Code:**
* In this program, we firstly read the dataset using pandas and then drop all the null values or the missing values in dataset.
* We then find the top 3 correlated features on which the target feature depends using the .corr() function.
* Then we build a and train linear regression model and split the data set to train and test using the fit and train_test_split functions.
* Once the model is trained, we make predictions using the predict method on the model.
* Then we evaluate the model by calculating the R^2 and RMSE(Root mean square error) values.The value of RMSE should be as minimal as possible and the value of R2 should be near to 1.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP5/Screenshots/Q2.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP5/Screenshots/Output2.PNG)


