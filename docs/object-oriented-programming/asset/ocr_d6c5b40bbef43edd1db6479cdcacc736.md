```
greatestNumber gnObject1;
gnObject1.initialize();
gnObject1.greaterNum();
gnObject1.displayNum();
return 0;
}
```

# Output:

The greatest number is:20

In Listing 45, the gnObject1 object of the GreatestNumber class has to call a member function, initialize(), to initialize the data members, variable1 and variable2. The only drawback of this approach is that if the user forgets to invoke the initialization function, the program operates on an object that has member variables with meaningless values (junk characters). It is because, when a variable is declared within a class, it just stores some junk characters (meaningless values) within it.

C++ offers a solution to this problem. While designing a class, you can include a special member function within the class that is executed whenever an object of the class is created. Such functions are called constructors. Constructors are the member functions of a class and are invoked when an instance of the class, to which they belong, is created. The distinguishing features of constructors are that they have the same name as that of the class.

Destructors, on the other hand, deinitialize the objects when they are destroyed. A destructor is automatically invoked when an object of a class goes out of scope. Therefore, a programmer is relieved of the task of clearing the memory space occupied by a data member every time an object goes out of scope.

Let's explain how to declare and use a constructor in a class.

# Exploring Constructors

A constructor is a special member function that allocates the memory and initializes the objects of its class. A constructor is distinct from other member functions of the class, as it has the same name as its class. It does not include a return type (not even void), as in case of a function. It executes automatically when a class is instantiated (object is created). Listing 46 shows the declaration of a constructor in a class (you can find this example in the SimpleConstructor.cpp file on the CD in the code\chapter 2 folder):

# Listing 46: Creating a Constructor in a Class

```
#include<iostream.h>
class NumberInitialization
{
int x,y;
public:
NumberInitialization()
{
cout<<"Constructor calling"<<endl;
x=1;
y=2;
cout<<"x"<<x<<endl;
```