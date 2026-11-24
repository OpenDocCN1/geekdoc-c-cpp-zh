This behavior of the environment in allocating and deallocating space for blocks is relatively simple. Procedure and function blocks are more complicated. Consider the following procedure declaration in C syntax:

```
void pO{
 int x;
 double y;
 ...
} /* p */
```

During execution, this declaration will not itself trigger an execution of the block of p, and the local variables x and y of p will not be allocated at the point of the declaration. Instead, memory for the variables x and y will be allocated only when p is called. Also, each time p is called, new memory for the local variables will be allocated. Thus, every call to p results in a region of memory being allocated in the environment. We refer to each call to p as an activation of p and the corresponding region of allocated memory as an activation record. A more complete description of the structure of activation records, and the information necessary to maintain them, is postponed to the discussion of procedures in Chapter 10.

It should be clear from these examples that, in a block-structured language with lexical scope, the same name may be associated with several different locations (though only one of these can be accessed at any one time). For instance, in the environment of the previous nested blocks example, the name x is bound to two different locations during execution of block D (lines 11–14), and the name y is bound to three different locations (though only the x and y of D are accessible at that time). We must therefore distinguish among a name, an allocated location, and the declaration that causes them to be bound. We will call the allocated location an object. That is, an object is an area of storage that is allocated in the environment as a result of the processing of a declaration. According to this definition, variables and procedures in C are associated with objects, but global constants and data types are not (since type and global constant declarations do not result in storage allocation).15 The lifetime or extent of an object is the duration of its allocation in the environment. The lifetimes of objects may extend beyond the region of a program where they may be accessed. For example, in the previous block example, the declaration of integer x in block A defines an object whose lifetime extends through block B, even though the declaration has a scope hole in B, and the object is not accessible from inside B. Similarly, it is possible for the reverse to happen: As explained later in this chapter in Section 7.7, an object can be accessible beyond its lifetime. When pointers are available in a language, a further extension of the structure of the environment is necessary. A pointer is an object whose stored value is a reference to another object.

In C, the processing of the declaration

```
int * x;
```

by the environment causes the allocation of a pointer variable x, but not the allocation of an object to which x points. Indeed, x may have an undefined value, which could be any arbitrary location in memory. To permit the initialization of pointers that do not point to an allocated object, and to allow a program to determine whether a pointer variable points to allocated memory, C allows the integer 0 to be used as an

15 This notion of object is not the same as that in object-oriented programming languages: see Chapter 5.