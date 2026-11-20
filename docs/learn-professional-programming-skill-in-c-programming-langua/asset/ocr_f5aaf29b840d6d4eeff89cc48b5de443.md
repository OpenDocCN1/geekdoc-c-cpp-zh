an object from the above class then that object can access the double variable y and the member function myfunc() outside from this class directly and cannot access the integer variable x outside from this class because the access level of the integer variable x is a private and private members cannot be accessed outside from the class where they are declared.

# The Features of Classes

The C++ classes provide the following features:

+   - Constructor
+   - Objects
+   - Destructor
+   - Encapsulation / Data Hiding
+   - Inheritance
+   - Operator Overloading
+   - Function Overriding
+   - Polymorphism

# Constructor

A constructor is a special member function of a class with the same name as its class name. The constructors are used to declare and initialize objects of a class. A constructor is only a way through which we can declare and initialize the objects of a class. A constructor initializes all the member data or member variables of a class when an object of that class is declared. A constructor gets calls or invokes automatically when an object of that class is declared. When a constructor gets calls or invokes then it initializes all the contents of the declared object. A constructor is called constructor because it constructs the values of the data member of a class. A constructor is a member function of a class like ordinary functions but the main difference is that a constructor is used to declare and initialize objects of a class and unlike ordinary functions a constructor does not return any value. Therefore, we do not specify the return type for a constructor. When we set the return type of a constructor then it generates an error even we cannot set its return type as void. We cannot declare a constructor as a virtual or a static