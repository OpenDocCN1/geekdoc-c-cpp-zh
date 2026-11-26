# Lesson 16. The STL String Class

The Standard Template Library (STL) supplies a container class that aids in string operations and manipulations. The `std::string` class not only dynamically resizes itself to cater to an application's requirement but also supplies useful functions (that is, methods that help manipulate a string and that work using it). Thus, it helps programmers make use of standard, portable, and tested functionality in applications and focus on developing features that are critical to their applications.

In this lesson, you learn

+   - Why string manipulation classes are necessary
+   - How to work with the STL `string` class
+   - How the STL helps you concatenate, append, find, and perform other string operations with ease
+   - How to use template-based implementation of the STL `string` class
+   - The `operator >>`, which has been supported by the STL `string` class since C++14

# The Need for String Manipulation Classes

In C++, a string is an array of characters. In Lesson 4, “Managing Arrays and Strings,” a simple character array was defined as following:

```
char sayHello[] = {'H','e','l','l','o',' ','W','o','r','l','d','','\0'};
```

sayHello is the declaration of a character array (also called a string) of a fixed (that is, static) length. As you see, this buffer can hold a string of limited length; it would soon be overrun if you tried to hold a greater number of characters in it. Resizing this statically allocated array is not possible. To overcome this constraint, C++ supplies dynamic allocation of data. Therefore, a more dynamic representation of a string array is

```
char* dynamicStr = new char[arrayLen];
```

dynamicStr is a dynamically allocated character array that can be instantiated to the length as stored in the value arrayLen, which can be determined at runtime, and hence it can be allocated to hold data of variable length. However, should you want to change the length of the array at runtime, you would first have to deallocate the allocated memory and then reallocate to hold the required data.

Things get complicated if these `char*` strings are used as member attributes of a class. Situations where an object of this class is assigned to another require the presence of a correctly programmed assignment operator and copy constructor. If these are not available, then two objects of the class might contain copies of a pointer, essentially pointing to the same `char` buffer in memory. The destruction of one object, releasing the buffer, can result in the invalidation of the pointer contained by the other object. This will cause an application