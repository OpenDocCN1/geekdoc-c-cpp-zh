pointer notation in a straightforward manner such as int a, account b etc. are called static objects. They exist till the program execution remains within the scope of the object. The object is lost as soon as the program execution goes out of its scope. For instance, we know that the scope of a variable is local to the block in which it is declared. Therefore, it cannot be called back afterwards.

C++ provides two operators as given below for dynamic allocation of memory.

+   - new for allocation of memory
+   - delete for deleting the allocated memory space

The new and delete can be used only in conjunction with pointer types. With operator new, objects can be created just when needed and memory allocated in the heap or what is known as free store. When the program execution reaches the statement, they will be created. The objects created with new can be deleted only with delete These operators are also called free store operators to indicate that they allocate and deallocate memory on the free store just when needed. These two operators give more flexibility to the programmer to allocate at any time and delete at will. The objects will not be lost when they go out of scope. They have to be specifically deleted, pending which the garbage collector, if any will deallocate the space after making sure that it is no longer required. We can allocate memory dynamically as given below:

```
float * float_var ;
```

```
float_var = new float ;
```

The above two statements together allocate space dynamically for the variable float_var of type float. Such a concept can also be extended to objects and other data types.

We can also combine the two statements into one as given below:

```
float * float_var = new float ;
```

This is about declaration. Once a float variable is declared as above, we can assign initial values as given below:

```
*float var = 20.0f ;
```

Even this can be combined with the previous statements as given below:

```
float * float_var = new float (20.0f) ;
```

Thus the memory space for float variable has been created using the operator new and initial values assigned. To delete the above variable we can declare as follows: