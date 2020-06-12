# Loops, List, Tuples, Functions in python
## Objective:
The goal of ICP  is to gain basic idea of Loop structures, List, Tuples, Set, Dictionary and Functions and to complete the following tasks:
1) Working with Loops and List Comprehensions.
2) Creating a function and calling it from main for printing alternative strings.
3) Wordcount of contents in a file

## Technologies and Softwares Used:
Pycharm
Python3.7

## Assignment:
### Problem 1: Write a program, which reads weights (lbs.) of N students into a list and convert these weights to kilograms in a separate list using loops and list comprehensions.

**Code:**
* In this program, first we take the user input for the range of the lists and initialize two lists lbs and kgs.
* We then run the for loop to enter the weights into lbs list.
* Using List comprehension, we define the list kgs for every element in lbs using the statement {kgs = [i/2.2046 for i in lbs]}
 
![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP2/Screenshots/weights.png)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP2/Screenshots/wordcount-output.png)

### Problem 2: Write a program that returns every other char of a given string starting with first using a function named “string_alternative”

**Code:**
* In this program, we define two fuctions 'main' and 'string_alternative'
* The main function takes the input from console and calls the string_alternative with parameter input word.
* String alternate characters are printed using the [::2] statement

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP2/Screenshots/string_alterantive.png)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP2/Screenshots/string-output.png)

### Problem 3: Write a python program to find the wordcount in a file for each line and then print the output. Finally store the output back to the file.

**Code:**
* Initially in this program, we initialized and dictionary count.
* We open the file in read mode and we through each word in each line using the for loop.
* If the word is not present in count, it adds the word with value 1 else just increments value.
* Finally, we save the output to another file called wc.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP2/Screenshots/wordcount.png)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP2/Screenshots/wordcount-output.png)

## YouTube Video:
https://youtu.be/VkOcSEIAq1Y

