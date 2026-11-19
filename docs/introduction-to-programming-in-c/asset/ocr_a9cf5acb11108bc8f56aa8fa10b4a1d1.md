members of the associated operand objects and will leave the sum in the data member of the target (this) operand, then it will do the same for the y data members.

The prototype declarations of these methods are as follows:

```
IntegerPoint ( ); IntegerPoint (int, int);
void putX (int); void putY (int); int getX(); int getY();
IntegerPoint operator+ (Point&);
```

The final two methods will be operator overloads that do a pre-increment and a post-increment of the data members of the IntegerPoint object, and their prototypes are the following:

```
IntegerPoint operator++ ( );
IntegerPoint operator++ (int);
```

+   3. Write a C++ program that accepts x and y coordinates for two IntegerPoint objects named A and B, instantiates the two objects, and initializes their values from the user inputs. Then the program calculates the expression A++ + B++ and displays the resulting values of the data members of A and B. After that, the program calculates the expression ++A + ++B and displays the resulting values of the data members of A and B.

+   4. Update the IntegerPoint class to include an operator== overload, which will compare two objects and return a Boolean value of true or false from the comparison. In order for a value of true to be returned, both x data members of the two objects being compared must be equal, as must both y data members.