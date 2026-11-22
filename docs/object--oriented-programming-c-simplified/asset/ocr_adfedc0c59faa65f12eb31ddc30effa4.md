```
70
80
76
ENTER THE NAME OF STUDENT
Manish
ENTER THE MARKS IN THREE SUBJECTS
64
79
90
STUDENT MERIT LIST
Kashap       79.333336
Maskara      77.666664
Vishnukant   75.333336
Manish       75
```

EXPLANATION : The class student has 5 data members : sname, m1, m2, m3 and per. For storing marks in three subjects we have m1, m2, m3. For storing percentage we have per and for name we have sname. We assume all marks are from 100. (Though no checking has been done through if). In the function input after taking marks we find the percentage and store them in per. In the main we are performing sorting on the basis of percentage as we generating the merit list of the students. As per is private we have made a public member function getper which returns per. In the main sorting is done on this function getper basis. Note whole object has been swapped while sorting is being done. For that we have taken a temporary object temp. Later we have displayed the merit list using show and for loop.

# 6.8 FRIEND FUNCTION

A friend function is totally a new concept in C++. As the name implies it will be a friend someone. We can make a function as a friend of a class and can allow that friend function to access private and public data members of that class. Friend functions are mostly used where two or more classes want to share a common function. We present a number of points about friend functions.

+   1. First of all friend is keyword. A friend function is created by placing the keyword friend in the function declaration but not in function definition. Exception is if you declare and define at the same place.
+   2. A friend function is a friend of the class in which it is declared.
+   3. A friend function is not a member function of the class and cannot be called from any object of the class using dot operator.
+   4. A friend function can have full access to the public, private and protected data member of the class to which it is a friend.