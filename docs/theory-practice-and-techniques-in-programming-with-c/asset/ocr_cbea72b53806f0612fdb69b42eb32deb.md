handy to represent various real entities like bank account, student record, payroll etc. A structure can also be built with data elements and functions as in the above example. But, structures are seldom built with functions. A class definition is similar to structure. A class will have declaration of data elements as well as functions. A class has a name tag. It contains variables and functions as illustrated in Figure 3.1.

![](bbox=[0.3, 0.22, 0.75, 0.49])

**Figure 3.1 Structure of class**

Note that similar to structures, a class definition also ends with a semi-colon. A class definition may consist of one or more variable declarations and additionally function declaration(s). The class is a keyword just like struct.

# ### *A simple class*

Let us look at an example of a class without any function. It is given below:

```
```
class Account {
int number;
double balance;
};
```
```

Every class is declared by class keyword. The class name tag follows it. In the above example, class name is Account. Then there is an opening brace. Just after the opening brace, the variables are to be declared. In class Account, we have declared two variables i.e. number as an integer and balance as a double

Let us now add a function to the class as given below:

```
```
class Account {
```
```