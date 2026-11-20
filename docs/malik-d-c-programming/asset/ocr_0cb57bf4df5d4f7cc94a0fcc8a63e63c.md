d. Invalid smart is the name of a class, not an object of this class. It cannot be used to call its member function print.

e. Invalid. superSmart is the name of a class. It cannot be used to access its members.

17. Between the preprocessor directive #ifndef and #endif. The definitions of the classes one and two can be placed between these directives as follows:

```
#ifndef H_one
#define H_one
//place the definition of the
//class one here
#endif
```

```
#ifndef H_two
#define H_two
//place the definition of the
//class two here
#endif
```

19. In a private inheritance, the public members of the base class are private members of the derived class. They can be accessed by the member functions (and friend functions) of the derived class. The protected members of the base class are private members of the derived class. They can be accessed by the member functions (and friend functions) of the derived class. The private members of the base class are hidden in the derived class. They can not be directly accessed in the derived class. They can be accessed by the member functions (and friend functions) of the derived class through the public or protected members of the base class.

21. In a public inheritance, the public members of the base class are public members of the derived class. They can be directly accessed in the derived class. The protected members of the base class are protected members of the derived class. They can be directly accessed by the member functions (and friend functions) of the derived class. The private members of the base class are hidden in the derived class. They cannot be directly accessed in the derived class. They can be accessed through the public or protected members of the base class.

23. The protected members of a base class can be directly accessed by the member functions of the derived class, but they cannot be directly accessed in a program that uses that class. The public members of a class can be directly accessed by the member functions of any derived class as well as in a program that uses that class.

25. The members setX, print, y, and setY are protected members in class third. The private members x of class first is hidden in class third, and it can be accessed in class third only through the protected and public members of class first.

27. Because the memberAccessSpecifier is not specified, it is a private inheritance. Therefore, all of the members of the class first become private members in class fifth.