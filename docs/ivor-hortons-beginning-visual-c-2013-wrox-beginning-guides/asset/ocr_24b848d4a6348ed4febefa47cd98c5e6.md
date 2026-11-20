# WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Inherited members of a class | A derived class inherits all the members of a base class except for constructors, the destructor, and the overloaded assignment operator. |
| Accessibility of inherited members of a class | Members of a base class declared as private in the base class are not accessible in any derived class. To obtain the effect of the keyword private but allow access in a derived class, you should use the keyword protected in place of private. |
| Access specifiers for a base class | A base class can be specified for a derived class with the keyword public, private, or protected. If none is specified, the default is private. Depending on the keyword specified for a base, the access level of the inherited members may be modified. |
| Constructors in derived classes | If you write a derived class constructor, you must arrange for data members of the base class to be initialized properly, as well as those of the derived class. |
| Virtual functions | A function in a base class may be declared as virtual. This allows other definitions of the function appearing in derived classes to be selected at execution time, depending on the type of object for which the function call is made. |
| Using override | When you define a virtual function in a derived class with the override modifier specified, the compiler will verify that a direct or indirect base class contains a virtual function with the same signature, and will issue an error message if this is not the case. |
| Final function members of a class | If a member function of a class is specified using the final modifier, a derived class cannot override the function. Any attempt to override the function will result in a compiler error message. |
| Final classes | A class that is final cannot be used as a base for another class. Attempting to use a final class as a base will result in a compiler error message. |
| Virtual destructors | You should declare class destructors as virtual in a class that can be a base for other classes. This ensures correct selection of a destructor for dynamically-created derived class objects. |