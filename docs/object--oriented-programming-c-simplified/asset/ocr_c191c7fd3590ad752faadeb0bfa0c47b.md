Name=Hari Mohan Pandey
Name=Man Mohan Pandey
Name=Vijay
Name=Ranjana

# EXPLANATION : The following code

```
demo*ptr []={
    new demo("Hari Mohan Pandey"),
    new demo("Man Mohan Pandey"),
    new demo("Vijay"),
    new demo("Ranjana"),
};
```

Creates four objects dynamically by using new operator and calling one argument constructor of char * type dynamically. The addresses of each object thus created are stored in the ptr array. The ptr is an array of objects ; ptr [0] gives first objects whose data member name has value "Hari Mohan Pandey", ptr [1] gives second objects whose data member name has value "Man Mohan Pandey" and so on. In the main size of ptr gives 16 as each pointer is of 4 bytes long and we have 4 such pointers. The sizeof (demo) gives 4 bytes as we have just one pointer variable name data member by a call to show we delete the objects created dynamically explicitly by writing delete ptr[i]. Note delete ptr or delete [] ptr won't work.

# 10.2 THE THIS POINTER

The this pointer is a special pointer which is a built-in pointer. It is a keyword. It stores the address of current object in context. That is the current object which can be referred using this pointer anywhere in the class. The this pointer can be used only inside the class i.e., only inside the member function of the class and cannot be used outside the class. The this pointer is a constant pointer. For an object of say class demo, type of this pointer will be demo* const this. For an object of say class temp, type of this pointer will be temp *const this. When a non static member's function is called for an object, the address of the object is passed as a hidden argument to the function. For example, the following function call

+   myDate.setMonth (3);
+   Can be interpreted as ways :
+   SetMonth (&myDate, 3);

The object's address is available from within the member function as the this pointer. It is legal, through unnecessary, to use this pointer when referring to members of the class. The expression ("this") is commonly used to return the current object from a member function.

# → Important Points About this Pointer

+   (a) It is an implicit pointer used by the system.
+   (b) It stores the address of the current object in reference.