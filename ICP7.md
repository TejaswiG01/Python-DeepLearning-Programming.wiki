# Natural Language processing
## Objective:
The goal of this ICP is to focus on text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model.

## Technology and Software Used:
Anaconda
Pycharm
Python3.7

## Assignment:
### Program 1: Change the classifier in the given code to: 
* **SVM and see how accuracy changes**
* **change the tfidf vectorizer to use bigram and see how the accuracy changes**    
* **Set argument stop_words = 'english'and see how accuracy changes**

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/1_a.PNG)

For this program, we first create the tfi-df vectors for all the cases. Then we call the SVC and NB Models and we fit the models with the train data given for all the cases.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/1_b.PNG)

Now for each case, we create the test data from the given dataset and calculate the predicted values with which we validate the test scores using accuracy score metrics

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/1_c.PNG)


### Program 2: Extract the following web URL text using BeautifulSoup (https://en.wikipedia.org/wiki/Google)and Save it in input.txt

**Code:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/2_3.PNG)

In this program, we firstly extracted the wiki page using urllib.request() and then parsed the contents of the wiki page to html using Beautiful Soup Package. Here the class - mw-parser-output is the content of the google wikipedia page. Finally we save the output in input.txt


### Program 3:  Apply the following on the “input.txt”and show output:
**a. Tokenization**
**b. POS**
**c. Stemming**
**d. Lemmatization**
**e. Trigram**
**f. Named Entity Reconition**

**Code:**
* Tokenization:

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/tokenisation_1.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/tokenisation_2.PNG)

* Pos:

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/pos.PNG)

* Stemming:

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/stemming.PNG)

* Lemmatization:

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/lemmatization.PNG)

* Trigram:

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/trigrams.PNG)

* Named Entity Recognization:

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP7/Screenshots/ner.PNG)

