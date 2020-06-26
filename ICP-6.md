# Clustering
## Objective:
The goal of this ICP is to focus on clustering techniques and to perform the following:
* Clustering using K-means
* Dimension reduction using PCA

## Technology and Software Used:
Anaconda
Python3.7

## Assignment:
### Program 1: 
* **Apply K means clustering in this data set provided below:https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy**
* **Remove any null values by the mean. Use the elbow method to find a good number of clusters with the KMeans algorithm**
* **Calculate the silhouette score for the above clustering**
* **Try feature scaling to see if it will improve the Silhouette score.**
* **Apply PCA on the same dataset.**
* **Bonus: Apply kmeans algorithm on the PCA result and Visualize the clustering of first bonus question** 

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/1.PNG)

For this program, we first the read the data using pandas library and then count the values of the tenure column to find the number of clusters from the dataset.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/2.PNG)

The code also finds the nulls in the dataset and counts the null values.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/3.png)

From the above output we can see that 'MINIMUNM_PAYMENTS' and 'CREDIT_LIMIT' columns have null values. So we replace the values with mean using the .mean() function. 
Next we split the data to get x and we display the null value count again just see that the values have been replaced.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/4.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/5.PNG)

The Elbow method is used for calculating the optimal number of clusters with KMeams Algorithm. It takes a list and in the range of clusters from 1 to 10 , it applies KMean for every iteration. When KMeans is applied to all the clusters, the mean is appended to the list. From the obtained mean a optimal cluster is found for the later steps

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/6.PNG) 

From the graph, we can see that k=3 is optimal. So we then apply Kmeans by taking k=3, train the model with 3 clusters, predict the cluster for each data point and finally calculate the Silhouette score.The score will help in deducing the mean distance between a sample and all other points in the same class and the next cluster. Next we apply standardisation by scaling to the dataset so as to assign equal priority to the variables and again find the Silhouette score after scaling. We can see that score has improved after standardization.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/7.PNG)

Next we apply PCA (Principle Component Analysis) to the scaled data which is an orthogonal transformation that reduces from 18 to 3 dimensions.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP6/Screenshots/8.PNG)

Now we perform Kmeans on the PCA data and find the Silhouette score. We plot the graph for Scaling+PCA+Kmeans clustering. When compare we see observe that the score decreases.



