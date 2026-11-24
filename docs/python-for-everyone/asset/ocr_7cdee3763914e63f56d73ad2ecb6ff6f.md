Then the __float__ special method is called. Here is a definition of that method:

```
def __float__(self) :
    return self.__numerator / self.__denominator
```

Define the special __repr__ method to create a string representation of an object.

Similarly, when an object is printed or otherwise converted to a string, Python will automatically call the special method __repr__ on the object. This method is supposed to build and return a meaningful string representation of the object’s value. For the Fraction class, we can have the method return the string containing the rational number in the form ’#/#’

```
def __repr__(self) :
    return str(self.__numerator) + "/" + str(self.__denominator)
```

Special methods can be defined for any of Python’s operators (see Table 1). The special methods are indicated with names that begin and end with two underscores. You should not directly call the special methods, but instead use the corresponding operator or function and let Python call the method for you.

It can be tempting to define operators for every class that you create, but you should only do so when the operator has a meaningful purpose. For the Fraction class, it makes sense to define special methods for the arithmetic operations +, -, *, /, **, and the logical operations ==, !=, <, >, <=, >=. In the following sections, we implement some of these and leave the others as an exercise.

# ## 9.11.4 Arithmetic Operations

All of the arithmetic operations that can be performed on a Fraction object should return the result in a new Fraction object. For example, when the statement

```
newFrac = frac1 + frac2
```

is executed, frac1 should be added to frac2 and the result returned as a new Fraction object that is assigned to the newFrac variable.

Let’s start with addition, which requires that we implement the __add__ special method:

```
def __add__(self, rhsValue) :
```

From elementary arithmetic, you know that two fractions must have a common denominator in order to add them. If they do not have a common denominator, we can still add them using the formula

![](bbox=[0.48, 0.68, 0.65, 0.71])

In Python code, the numerator and denominator are computed using the instance variables from the two objects referenced by self and rhsValue:

```
num = self.__numerator * rhsValue.__denominator +
    self.__denominator * rhsValue.__numerator
den = self.__denominator * rhsValue.__denominator
```

After computing the numerator and denominator, we must create and return a new Fraction object from these values

```
return Fraction(num, den)
```

We do not have to worry about converting the rational number resulting from the addition to the reduced form because this will be taken care of in the constructor when the new object is created.