+   • Pure virtual functions are the virtual functions with no body of their own and their prototypes are equated to zero.
+   • Abstract class is one the instances of which are not created, but used in the class hierarchy.
+   • The assignment of an object of derived class to an object of base type leads to object slicing.
+   • In the inheritance hierarchy, the execution of constructor in the base class is followed by that of the constructor in the derived class. But, the order of destructors’ execution is reverse.
+   • The derived class’ destructor executes first and later the base class’ destructor.
+   • When a pointer to base class type is used to deal with an object of derived type, at the time of destruction of the derived object, only the destructor in the base class executes, which is not acceptable. So, virtual destructor is used to ensure that the destructor in the derived class executes first and then the destructor in the base class.
+   • When a class is publicly derived, the public and protected members of the base class become the public and protected members of the derived class respectively.
+   • When a class is privately derived, the public and protected members of the base class become the private members of the derived class.
+   • When a class is protectedly derived, the public and protected members of the base class become the protected members of the derived class.
+   • In all the above three cases, the private members of the base class are not inherited at all into the derived class.
+   • Containership is another way of reusing code, where objects of one class are made the members of another class. Here the objects of some class, which are made the members of another class are said to have been entrusted with some responsibility (implemented through their member data and member functions) to carry out. This is called delegation. Constructors, destructors, user-defined new operators, user-defined assignment operators and friend relationships can not be inherited.

# REVIEW QUESTIONS

+   16.1 What is inheritance?
+   16.2 What are the advantages offered by inheritance?
+   16.3 What is the use of protected access specifier?
+   16.4 Define single level inheritance. Give an example.
+   16.5 Define multiple inheritance. Give an example.
+   16.6 What is function overriding?
+   16.7 What is multilevel inheritance? Give an example.
+   16.8 What is hybrid inheritance? Give an example.
+   16.9 In inheritance relationship, what is the order of construction and destruction?
+   16.10 What is private inheritance?
+   16.11 What is public inheritance?
+   16.12 What is protected inheritance?