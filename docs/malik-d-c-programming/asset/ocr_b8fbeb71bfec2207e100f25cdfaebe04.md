```
x = a;
}
void myClass::printX() const
{
cout << x;
}
void myClass::printCount()
{
cout << count;
}
void myClass::incrementCount()
{
count++;
}
myClass::myClass(int a)
{
x = a;
}
```

+   e. myClass myObject1(5);

+   f. myClass myObject2(7);

g. The statements in Lines 1 and 2 are valid.
The statement in Line 3 should be: myClass::printCount ().
The statement in Line 4 is invalid because the member function printX is not a static member of the class, and so cannot be called by using the name of class.
The statement in Line 5 is invalid because count is a private static member variable of the class.

+   h. 5
+   2
+   2
+   3
+   14
+   3
+   3

# Chapter 11

+   1. a. false; b. false; c. true; d. true; e. true; f. true; g. true; h. true; i. false; j. false; k. true

+   3. Some of the member variables that can be added to the class employeeType are: department, salary, employeeCategory (such as supervisor and president), and employeeID. Some of the member functions are: setInfo, setSalary,