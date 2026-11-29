```
Account Lakshmi; //creation of object Lakshmi
Lakshmi.number =003; //Assigning value to number
Lakshmi.balance =200075.00; //Assigning value to balance
Lakshmi.display(); //printing number and balance
}
```

In main function, we first create object Vinay and assign values to the variables. Then we call Vinay.display() to print the account number and balance of object Vinay. Then we create objects Mani and Lakshmi and assign values and then print them. After Compiling and executing the program we get the results as given below:

> *Result of Program 3.3*
> Account number =1 Balance =10001
> Account number =2 Balance =2467.45
> Account number =3 Balance =200075

We have got the values of all the three objects.

# Class Constructors and Destructors

Because classes have complicated internal structures, including data and functions, object initialization and cleanup for classes is much more complicated than it is for simple data structures. Constructors and destructors are special member functions of classes that are used to construct and destroy class objects. Construction may involve memory allocation and initialization for objects. Destruction may involve cleanup and deal location of memory for objects.

Like other member functions, constructors and destructors are declared within a class declaration. They can be defined inline or external to the class declaration. Constructors can have default arguments. Unlike other member functions, constructors can have member initialization lists. The following restrictions apply to constructors and destructors:

+   - Constructors and destructors do not have return types nor can they return values.
+   - References and pointers cannot be used on constructors and destructors because their addresses cannot be taken.