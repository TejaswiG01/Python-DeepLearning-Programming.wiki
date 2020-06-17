# Object Oriented Concepts and NumPy Package
## Objective:
The goal of ICP  is to understand the Object Oriented concepts such as classes, constructors, 
inheritance, data encapsulation and to complete the following tasks:
1) Creating class, constructor, methods, instances and implement inheritance 
2) Web scraping and web parsing with BeautifulSoup
3) Using the NumPy library 

## Technologies and Softwares Used:
Pycharm
Python3.7

## Assignment:
### Program 1: Create a class Employee and then do the following:
  * **Create a data member to count the number of Employees**
  * **Create a constructor to initialize name, family, salary, department**
  * **Create a function to average salary**
  * **Create a Fulltime Employee class and it should inherit the properties of Employee class**
  * **Create the instances of Fulltime Employee class and Employee class and call their member functions.**

**Code:**
* In this program, first we take created a data member 'countEmployees' to count the number of employees in the class Employee.
* Then created a constructor to initialize name, family, salary and department.
* Created a function in class Employees to find the average salaries of employees (avgsalary).
* To depict inheritance, we created a class FulltimeEmployee that extends Employee and this class inherits all the properties of the superclass.
* Finally we created instances of both the classes to call their member functions
 
![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/class%201.PNG)
![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/class%202.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/op1.PNG)

### Program 2: Write a simple program that parse a Wiki page mentioned below and follow the instructions:https://en.wikipedia.org/wiki/Deep_learning

* **Print out the title of the page**
* **Find all the links in the page (‘a’ tag)**
* **Iterate over each tag(above) then return the link using attribute "href" using get**
* **Save all the links in the file**

**Code:**
* In this program, we firstly extracted the wiki page using request.get and then parsed the contents of the wiki page using Beautiful Soup Package
* We then used data.find_all() function to get all the 'a' tags and iterated over them to get the href of the link.
* Then saved the output to a text file

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/webscrap.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/op2.PNG)

### Problem 3: Using NumPy create random vector of size 20 having only floatin the range 1-20. Then reshape the array to 4 by 5 Then replace the max in each row by 0(axis=1)

**Code:**
* Initially in this program, we created a list array and used the random.uniform() method to initialize the array with random float values in the range 1 to 20.
* We then used the reshape() method to resize the array into 4X5 matrix. 
* Used the numpy and max function here to find the highest value in each row and replace it with 0.
* Finally, we save the output to another file called outputtxt.

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/numpy.PNG)

**Output:**

![](https://github.com/TejaswiG01/Python-DeepLearning-Progrmming/blob/master/ICP3/Screenshots/op3.PNG)

## YouTube Video:
https://youtu.be/VkOcSEIAq1Y

