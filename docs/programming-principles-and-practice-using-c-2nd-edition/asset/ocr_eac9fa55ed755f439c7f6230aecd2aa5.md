Note that when we delete a vector, its destructor is called. For example:

```
vector* p = new vector(s);   // allocate a vector on free store
delete p;                    // deallocate
```

# Creating the vector on the free store, the new operator

+   • First allocates memory for a vector
+   • Then invokes the vector's constructor to initialize that vector; the constructor allocates memory for the vector's elements and initializes those elements

# Deleting the vector, the delete operator

+   • First invokes the vector's destructor; the destructor invokes the destructors for the elements (if they have destructors) and then deallocates the memory used for the vector's elements
+   • Then deallocates the memory used for the vector

Note how nicely that works recursively (see §8.5.8). Using the real (standard library) vector we can also do

```
vector<vector<double>>* p = new vector<vector<double>>(10);
delete p;
```

Here, delete p invokes the destructor for vector<vector<double>>; this destructor in turn invokes the destructor for its vector<double> elements, and all is nearly cleaned up, leaving no object undestroyed and leaking no memory.

Because delete invokes destructors (for types, such as vector, that have one), delete is often said to destroy objects, not just deallocate them.

As usual, please remember that a “naked” new outside a constructor is an opportunity to forget to delete the object that new created. Unless you have a good (that is, really simple, such as Vector ref from §13.10 and §E.4) strategy for deleting objects, try to keep news in constructors and deletes in destructors.

So far, so good, but how do we access the members of a vector, given only a pointer? Note that all classes support the operator . (dot) for accessing members, given the name of an object:

```
vector v(4);
int x = v.size();
double d = v.get(3);
```