A note is in order about compiling the code from Displays 17.4, 17.5, and 17.6. A safe solution to the compilation of this code is to #include the template class definition and the template function definitions before use, as we did. In that case, only the file in Display 17.5 needs to be compiled. Be sure that you use the #ifndef #define #endif mechanism to prevent multiple file inclusion of all the files you are going to #include.

Also note that the implementation of the overloaded insertion operator << has been placed in the header file rather than the implementation file. This may seem unusual, but it is quite common when using friend functions or operators within a template. Although we are defining << like it is a member of GenericList, recall that friend functions really exist outside the class and are part of the namespace. The compiler will have an easy time finding the implementation of << this way when the class is included from other files.

If you want to separate the implementation of the overloaded friend insertion operator << from the header, then it requires a little bit of extra work. We must make a forward declaration of the << operator which in turn requires a forward declaration of the GenericList class. Display 17.7 illustrates the required changes to generlist.h while Display 17.8 illustrates the changes to generlist.cpp, which simply has the additional implementation.

# DISPLAY 17.7 Interface for the Class Template GenericList Without Implementation (part 1 of 2)

```
1 //This version moves the implementation of the overloaded <<
2 //to the .cpp file, but requires adding some forward declarations.
3 #ifndef GENERICLIST_H
4 #define GENERICLIST_H
5 #include <iostream>
6 using namespace std;
7 
8 namespace listsavitch
9 {
10   template<class ItemType>
11   class GenericList;
12   //We need a forward declaration of the GenericList template
13   //class for the friend header declaration that comes right after it.
14  
15   template<class ItemType>
16   ostream& operator <<(ostream& outs, const GenericList<ItemType>& the_list);
17   //Forward declaration of the friend << for the definition inside the
18   //GenericList class below. These must be defined here since << is not
19   //a member of the class.
20   template<class ItemType>
```