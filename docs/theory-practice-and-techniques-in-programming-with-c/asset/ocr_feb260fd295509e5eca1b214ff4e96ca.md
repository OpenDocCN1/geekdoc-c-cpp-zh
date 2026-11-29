```
int number;

double balance;

void display () {
cout<<balance;
};
```

We have added a function called display to the class Account. In this case, the function name is display. It returns void or nothing. It does not receive any parameter. The function header is similar to “C” function headers. It follows the same as the function proto-type of “C” language. Here we have given the complete function as part of the class.

# Member functions and data members

Functions declared in a class are called member functions. The member functions provide the interface to access the variables in the class. The variables are called data members. There is no restriction as to the maximum or minimum number of member functions or data members. They can be specified in any order although it is a common practice to list the data before functions.

# Object

Object is an instance of a class or in other words object is a replica of the class. When analyzed in the context of structure, an object can be considered to be a variable of type class, similar to structure variables. A class provides a blueprint for the object. In the above example, Account is a class. Every person’s account is an object. This means that each account holder has a number and balance. But all accounts use the same template. Thus, any number of replicas (objects) can exist for each class. This is the relationship between object and a class. The relationship is illustrated pictorially below.

While class holds generic data structure, objects hold specific and unique data as illustrated in Figure3.2. Thus one class can give rise to many objects.