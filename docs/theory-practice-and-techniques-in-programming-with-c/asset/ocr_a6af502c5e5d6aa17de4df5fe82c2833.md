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

# Result of Program 3.1

```
Account number =1 Balance =10001
```

We have successfully executed an object oriented program. To understand the program completely, we must understand the concepts clearly.