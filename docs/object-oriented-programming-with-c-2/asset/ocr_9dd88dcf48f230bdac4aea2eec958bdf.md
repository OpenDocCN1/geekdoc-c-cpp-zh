```
1.get();
1.display();

beta m;
m.get();
m.display();

getch();
return 0;
}
```

# Input-Output:

Enter a value for a
10
a = 10
Enter a value for b
20
b = 20

# Explanation

In Program 13.23, class alpha is defined outside of main(). The class beta is defined within the body of main(). In the main(), 1 is declared to be an object of alpha. The object invokes its member functions get() and display() to accept and display its member data respectively, m is declared to be an object of beta. The object invokes its member functions get() and display() to accept and display its member data respectively. Note that objects of beta can not be declared outside of main(). But the objects of alpha can be declared either before or even after main() if the program were to continue after main().

# 13.17 Local Object versus Global Object

The objects declared within a function are called local objects and those declared outside of functions are called global objects. The scope and lifetime of the local objects and those of global objects are different. The scope of the local objects is within the function in which it is declared only. The lifetime of the local objects is the time duration of the execution of the function. Contrary to this, the scope of a global object is from the point of declaration till the end of the program. (If the source program is split across different files, it can even be accessed in other files by redeclaring the object with the additional keyword extern) and the lifetime is the entire duration of the execution of the program. Since we can declare a local object and a global object with the same name simply because they belong to different storage classes, we would differentiate the global object from the local object by prefixing : before the global object. Program 13.24 illustrates this concept.