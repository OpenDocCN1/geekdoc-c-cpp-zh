
handy to represent various real entities like bank account, student record, payroll etc. A structure can also be built with data elements and functions as in the above example. But, structures are seldom built with functions. A class definition is similar to structure. A class will have declaration of data elements as well as functions. A class has a name tag. It contains variables and functions as illustrated in Figure 3.1.

![](img/a731e61117de9fb6458a81831effc8ca_116_0.png)

**Figure 3.1 Structure of class**

Note that similar to structures, a class definition also ends with a semi-colon. A class definition may consist of one or more variable declarations and additionally function declaration(s). The class is a keyword just like struct.

## A simple class

Let us look at an example of a class without any function. It is given below:

```
class Account {
int number;
double balance;
};
```

Every class is declared by class keyword. The class name tag follows it. In the above example, class name is Account. Then there is an opening brace. Just after the opening brace, the variables are to be declared. In class Account, we have declared two variables i.e. number as an integer and balance as a double

Let us now add a function to the class as given below:

```
class Account {
int number;
double balance;
void display () {
cout<<balance;
}
};
```

We have added a function called display to the class Account. In this case, the function name is display. It returns void or nothing. It does not receive any parameter. The function header is similar to “C” function headers. It follows the same as the function proto-type of “C” language. Here we have given the complete function as part of the class.

## Member functions and data members

Functions declared in a class are called member functions. The member functions provide the interface to access the variables in the class. The variables are called data members. There is no restriction as to the maximum or minimum number of member functions or data members. They can be specified in any order although it is a common practice to list the data before functions.

## Object

Object is an instance of a class or in other words object is a replica of the class. When analyzed in the context of structure, an object can be considered to be a variable of type class, similar to structure variables. A class provides a blueprint for the object. In the above example, Account is a class. Every person’s account is an object. This means that each account holder has a number and balance. But all accounts use the same template. Thus, any number of replicas (objects) can exist for each class. This is the relationship between object and a class. The relationship is illustrated pictorially below.

While class holds generic data structure, objects hold specific and unique data as illustrated in Figure 3.2. Thus one class can give rise to many objects.

![](img/a731e61117de9fb6458a81831effc8ca_118_0.png)

Figure 3.2: Objects or Instances of class account

Objects have names and their own data. The data members of the class provide for declarations for the type of variables in a class, which in turn the objects will use. The functions may contain code. In C++, the variables and the functions declared within the class are called members of the class. Although the objects can have their own copy of the member functions, it may not be necessary. They can share one copy of the member functions.

## Access control

The access to data members and member functions of a class or structure can be controlled by using the following keywords:

- private
- public

The members, either the data members or the member functions, if declared private, can be accessed only from within the class. In the examples of class and structure given earlier, we have not specified any access control keyword. The default access is public for structure and private for class. Since default access is private in the class, the access control will be assumed to be private in the class i.e. the data can be accessed only from within the class. The objects outside the class can access its private data members only through the **member functions** of the class that are declared public. The member functions cannot be accessed from outside if they are also declared private. Therefore, the member functions have to be declared public for meaningful programs. If the member functions or data members are declared public then they can be accessed from outside the class. The data members should not be declared public since it will defeat the very purpose of data hiding, which is one of the essential requirements of OOP. However, the member functions are usually declared public. Declaring both the functions and data as private will totally shield the class from outside world and therefore it does not serve any useful purpose.

> **A member function** of a class is a function that has its definition or its prototype within the class definition like any other variable.

Using the concepts learnt so far, let us write a program to create a class for Account and then display the account number and balance. Look at the program given below:

### Program 3.1

```cpp
//To demonstrate a simple class and object

#include <iostream>
using namespace std;

class Account { // class tag
public:

int number; // Data member declaration
double balance;
public:

void display() { //Member function declaration
cout<<"Account number =" <<number;
cout<<"Balance =" <<balance;
}
};

int main() {

Account Vinay; //creating object

Vinay.number =001;//Assigning values to object variables
Vinay.balance =10001.00;
Vinay.display(); //calling a member function
```

### THEORY

Let us read line by line and try to understand the program. The first line is a comment statement with no implications with regard to execution. The second line contains the name of the file to be included, namely <iostream>.

The opening brace indicates the beginning of the block for class Account. The fifth line contains access control statement public: for the data members. Although the variables are generally not declared public, it is done here to illustrate a concept. We have two variables declared as given below at lines 6 and 7.

Line 6: int number;

Line 7: double balance;

We want to declare the account number as an integer and the balance as a double precision floating point number. Then at line 8, we have access control statement for the member function, public: It is followed by declaration for a function display

Line 9: void display() {

The opening brace indicates beginning of the block for the function display. The “display” is the name of the function. The function does not return any data and hence return data type is declared as void. The function does not receive any values as indicated by empty parentheses after the name of the function.

The statement in the function at line 10 is for printing ‘Account number =’ followed by the value contained in the variable number. Line 11 is for printing ‘Balance =’ followed by the value contained in the variable balance. Note that number and balance are the variables. This is followed by two closing braces, one corresponding to function display() and the other corresponding to class Account. A semicolon follows the second closing brace. This completes the definition of class Account that contains two variables and one function. One more line is left blank to improve readability.

Readability is the ease with which a reader can understand a written text. In natural language, the readability of text depends on its content (the complexity of its vocabulary and syntax) and its presentation (such as typographic aspects like font size, line height, and line length).

At line 15, we find the declaration of the familiar main function. We have been using the function main() in the examples seen so far. Note that all programs will have main() function. The main() indicates where the program execution has to start.

Line 16 is new to us. We declare

Account Vinay;

Here, we are creating an object named Vinay of type Account class. This is similar to declaration of structure variable. Note that we have created an object Vinay of class Account. Therefore, Vinay will have two variables of number and balance of basic data type int and double respectively. Now, we assign values to the variables in the object Vinay in the next two lines

We assign 001 to number in Vinay by stating

Vinay.number = 001 ;

Again we assign 10001.00 to balance in Vinay object as follows:

Vinay.balance = 10001.00;

Notice that we are making the assignment of values directly to the variables of the object outside the class Account. This has become possible since the data members were declared public. Had they been declared private we cannot directly assign the values. In that case we have to access the data members only through a public function in the class

Now we call display pertaining to Vinay in the next statement as given below:

Vinay.display ( ) ;

The next line contains closing braces corresponding to the main function

> Note: In C++, we type the opening brace in the next blank line after the class declaration and function declaration. In the program above and in the rest of the book, the author has given the brace just after the class name as well as function name. It does not matter how it is written. What is needed is the declaration of the class or function, followed by an opening brace. The style is entirely left to the choice of the programmer.

The result of the program is given below:

### Result of Program 3.1

```
Account number =1 Balance =10001
```

We have successfully executed an object oriented program. To understand the program completely, we must understand the concepts clearly.
