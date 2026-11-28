+   21. A destructor is a member function that is automatically called when an object is __________.
+   22. A destructor has the same name as the class, but is preceded by a(n) __________ character.
+   23. A constructor whose parameters all have default values is a(n) __________ constructor.
+   24. A class may have more than one constructor, as long as each has a different __________.
+   25. A class may only have one default __________ and one __________.
+   26. In general it is considered good practice to have member functions avoid doing __________.
+   27. When a member function forms part of the interface through which a client program can use the class, the function must be __________.
+   28. When a member function performs a task internal to the class and should not be called by a client program, the function should be made __________.
+   29. True or false: A class object can be passed to a function, but cannot be returned by a function.
+   30. True or false: C++ class objects are always passed to functions by reference.
+   31. It is considered good programming practice to store the declaration for a class, its function definitions, and the client program that uses the class in __________ files.
+   32. If you were writing a class declaration for a class named Canine and wanted to place it in its own file, what should you name the file? __________
+   33. If you were writing the definitions for the Canine class member functions and wanted to place these in their own file, what should you name the file? __________
+   34. A structure is like a class, but normally only contains member variables and no __________.
+   35. By default, are the members of a structure public or private? __________
+   36. Before a structure variable can be created, the structure must be __________.
+   37. When a structure variable is created its members can be initialized with either a(n) __________ or a(n) __________.
+   38. The __________ operator is used to access structure members.

39. An Inventory structure is declared as follows:

```
struct Inventory
{
   int itemCode;
   int qtyOnHand;
};
```

Write a definition statement that creates an Inventory variable named trivet and initializes it with an initialization list so that its code is 555 and its quantity is 110.