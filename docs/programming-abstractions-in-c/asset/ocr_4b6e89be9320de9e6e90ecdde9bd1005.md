is to illustrate the structure of class definitions in C++. Given these limitations and the need to manage the complexity of the example, it makes sense to limit the design goals so that the Rational class implements only the arithmetic operations defined in Figure 6-7.

# ## The private state of the Rational class

For the Rational class, the private state is easy to specify. A rational number is defined as the quotient of two integers. Each rational object must therefore keep track of these two integers. The declarations of the instance variables that will go into the private section will therefore look something like this:

```
int num;
int den;
```

The names for these variables are shortened versions of the mathematical terms numerator and denominator, which refer to the upper and lower parts of a fraction.

It is interesting to note that the instance variables of the Point class and the Rational class are the same except for the variable names. The values maintained by each of these classes consist of a pair of integers. What makes these classes different is the interpretation of that data, which is reflected in the operations each class supports.

# ## Constructors for the Rational class

Given that a rational number represents the quotient of two integers, one of the constructors will presumably take two integers representing the components of the fraction. Having such a constructor makes it possible, for example, to define the rational number one-third by calling Rational(1, 3). The prototype for this form of the constructor—which is the only part of the definition that goes into the interface—looks like this:

```
Rational(int x, int y);
```

Although it isn't necessary to think about the implementation at this stage in the process, keeping implementation issues at least at the back of your mind can sometimes save you headaches later on. In this case, it is worth recognizing that it isn't appropriate to implement this constructor in the following form:

```
Rational(int x, int y) {
    num = x;
    den = y;
}
```

![](bbox=[0.43, 0.75, 0.48, 0.79])