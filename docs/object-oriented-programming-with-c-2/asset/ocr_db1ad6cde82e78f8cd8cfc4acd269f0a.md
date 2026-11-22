# 14.3 Types of Constructors

Depending on how the member data of objects are provided with values while they are declared, we classify the constructors into the following four types:

+   1. Default constructor
+   2. Parameterized constructor
+   3. Copy constructor
+   4. Dynamic constructor

# 14.3.1 Default Constructor

A constructor which does not take any arguments is called the default constructor. Suppose A is a class, the default constructor in the class takes the following form:

```
A()
{
   statements;
}
```

The statements within the body of the function assign the values to the member data of the class. Note that the name of the constructor is same as the class name and no return type is specified not even void. In line with the definition, the constructor is not provided with any arguments.

Now, when we declare an object of A type as A a; the member data of a are filled with the values specified in the body of the constructor.

# EXAMPLE

Following is the default constructor in the integer class:

```
integer ()
{
   x = 0;
}
```

Once the constructor is made available in the class integer. When an object is created the member data x of the object is set to 0.

```
integer a;
```

Here the value of a.x would be zero.

Program 14.1 Default Constructor in Integer Class

```
#include <iostream.h>
class integer
{
   private:
   int x;
   public:
   integer()
```