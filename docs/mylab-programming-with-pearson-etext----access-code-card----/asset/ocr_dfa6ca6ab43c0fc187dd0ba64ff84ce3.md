# Releasing Dynamic Memory with delete

To destroy a dynamically allocated object and free the space for the object, use the delete operator as follows:

```
delete timePtr;
```

This statement first calls the destructor for the object to which timePtr points, then deallocates the memory associated with the object, returning the memory to the free store.

**Common Programming Error 10.2** Not releasing dynamically allocated memory when it’s no longer needed can cause the system to run out of memory prematurely. This is sometimes called a “memory leak.”

**Error-Prevention Tip 10.1** Do not delete memory that was not allocated by new. Doing so results in undefined behavior.

**Error-Prevention Tip 10.2** After you delete a block of dynamically allocated memory be sure not to delete the same block again. One way to guard against this is to immediately set the pointer to nullptr. Deleting a nullptr has no effect.

# Initializing Dynamic Memory

You can provide an initializer for a newly created fundamental-type variable, as in

```
double *ptr = new double( 3.14159 );
```

which initializes a newly created double to 3.14159 and assigns the resulting pointer to ptr. The same syntax can be used to specify a comma-separated list of arguments to the constructor of an object. For example,

```
Time *timePtr = new Time( 12, 45, 0 );
```

initializes a new Time object to 12:45 PM and assigns the resulting pointer to timePtr.

# Dynamically Allocating Built-In Arrays with new []

You can also use the new operator to allocate built-in arrays dynamically. For example, a 10-element integer array can be allocated and assigned to gradesArray as follows:

```
int *gradesArray = new int[ 10 ];
```

which declares int pointer gradesArray and assigns it to a pointer to the first element of a dynamically allocated 10-element array of ints. The parentheses following new int[10] value initialize the array's elements—fundamental numeric types are set to 0, bools are set to false, pointers are set to nullptr and class objects are initialized by their default constructors. The size of an array created at compile time must be specified using an integral constant expression; however, a dynamically allocated array's size can be specified using any non-negative integral expression that can be evaluated at execution time.

# C++11: Using a List Initializer with a Dynamically Allocated Built-In Array

Prior to C++11, when allocating a built-in array of objects dynamically, you could not pass arguments to each object's constructor—each object was initialized by its default construc-