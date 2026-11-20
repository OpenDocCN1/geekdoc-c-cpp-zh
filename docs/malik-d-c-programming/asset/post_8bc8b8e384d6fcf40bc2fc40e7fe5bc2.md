
public:
.
.
private:
    int x;
    int lenP;
    int *p;
};

Also, consider the following statements (see Figure 12-13):

```
ptrMemberVarType objectOne;
ptrMemberVarType objectTwo;
```

![](img/aa84ba351d82a9d82a66bc1df372151c_892_0.png)

FIGURE 12-13 Objects objectOne and objectTwo

## Destructor

The object objectOne has a pointer member variable p. Suppose that during program execution, the pointer p creates a dynamic array. When objectOne goes out of scope, all of the member variables of objectOne are destroyed. However, p created a dynamic array, and dynamic memory must be deallocated using the operator delete. Thus, if the pointer p does not use the delete operator to deallocate the dynamic array, the memory space of the dynamic array will stay marked as allocated, even though it cannot be accessed. How do we ensure that when p is destroyed, the dynamic memory created by p is also destroyed? Suppose that objectOne is as shown in Figure 12-14.

![](img/aa84ba351d82a9d82a66bc1df372151c_892_1.png)

FIGURE 12-14 Object objectOne and its data

Recall that if a class has a destructor, the destructor automatically executes whenever a class object goes out of scope (see Chapter 10). Therefore, we can put the necessary code in the destructor to ensure that when objectOne goes out of scope, the memory created by the pointer p is deallocated. For example, the definition of the destructor for the class ptrMemberVarType is:

```
ptrMemberVarType::~ptrMemberVarType()
{
    delete [] p;
}
```

Of course, you must include the destructor as a member of the class in its definition. Let us extend the definition of the class ptrMemberVarType by including the destructor. Moreover, the remainder of this section assumes that the definition of the destructor is given previously—that is, the destructor deallocates the memory space pointed to by p.

```
class ptrMemberVarType
{
public:
    ~ptrMemberVarType();
    .
    .
    .
private:
    int x;
    int lenP;
    int *p;
};
```

> NOTE For the destructor to work properly, the pointer p must have a valid value. If p is not properly initialized (that is, if the value of p is garbage) and the destructor executes, either the program terminates with an error message or the destructor deallocates an unrelated memory space. For this reason, you should exercise extra caution when working with pointers.

## Assignment Operator

This section describes the limitations of the built-in assignment operators for classes with pointer member variables. Suppose that objectOne and objectTwo are as shown in Figure 12-15.

![](img/aa84ba351d82a9d82a66bc1df372151c_894_0.png)

FIGURE 12-15 Objects objectOne and objectTwo

Recall that one of the built-in operations on classes is the assignment operator. For example, the statement:

```
objectTwo = objectOne;
```

copies the member variables of objectOne into objectTwo. That is, the value of objectOne.x is copied into objectTwo.x, and the value of objectOne.p is copied into objectTwo.p. Because p is a pointer, this member-wise copying of the data would lead to a shallow copying of the data. That is, both objectTwo.p and objectOne.p would point to the same memory space, as shown in Figure 12-16.

![](img/aa84ba351d82a9d82a66bc1df372151c_894_1.png)

FIGURE 12-16 Objects objectOne and objectTwo after the statement objectTwo = objectOne; executes

Now, if objectTwo.p deallocates the memory space to which it points, objectOne.p would become invalid. This situation could very well happen if the class ptrMemberVarType has a destructor that deallocates the memory space pointed to by p when an object of type ptrMemberVarType goes out of scope. It suggests that there must be a way to avoid this pitfall. To avoid the shallow copying of data for classes with a pointer member variable, C++ allows the programmer to extend the definition of the assignment operator. This process is called overloading the assignment operator. Chapter 13 explains how to accomplish this task by using operator overloading. Once the assignment operator is properly overloaded, both objectOne and objectTwo have their own data, as shown in Figure 12-17.

![](img/aa84ba351d82a9d82a66bc1df372151c_895_0.png)

FIGURE 12-17 Objects objectOne and objectTwo

## Copy Constructor

When declaring a class object, you can initialize it by using the value of an existing object of the same type. For example, consider the following statement:

```
ptrMemberVarType objectThree(objectOne);
```

The object objectThree is being declared and is also being initialized by using the value of objectOne. That is, the values of the member variables of objectOne are copied into the corresponding member variables of objectThree. This initialization is called the default member-wise initialization. The default member-wise initialization is due to the **copy constructor** provided by the compiler. Just as in the case of the assignment operator, because the class `ptrMemberVarType` has member variables that are pointers, this default initialization would lead to a shallow copying of the data, as shown in Figure 12-18. (Assume that `objectOne` is given as before.)

![](img/aa84ba351d82a9d82a66bc1df372151c_895_1.png)

FIGURE 12-18 Objects objectOne and objectThree

Before describing how to overcome this deficiency, let us describe one more situation that could lead to a shallow copying of the data. The solution to both these problems is the same.

Recall that as parameters to a function, class objects can be passed either by reference or by value. Remember that the class `ptrMemberVarType` has the destructor, which deallocates the memory space pointed to by p. Suppose that `objectOne` is as shown in Figure 12-19.

![](img/aa84ba351d82a9d82a66bc1df372151c_896_0.png)

Let us consider the following function prototype:

```
void destroyList(ptrMemberVarType paramObject);
```

The function destroyList has a formal value parameter, paramObject. Now consider the following statement:

```
destroyList(objectOne);
```

In this statement, objectOne is passed as a parameter to the function destroyList. Because objectOne is passed by value to paramObject, the copy constructor copies the member variables of objectOne into the corresponding member variables of paramObject. Just as in the previous case, paramObject.p and objectOne.p would point to the same memory space, as shown in Figure 12-20.

![](img/aa84ba351d82a9d82a66bc1df372151c_896_1.png)

Because objectOne is passed by value, the member variables of paramObject should have their own copy of the data. In particular, paramObject.p should have its own memory space. How do we ensure that this is, in fact, the case?

If a class has pointer member variables:

- During object declaration, the initialization of one object using the value of another object will lead to a shallow copying of the data if the default member-wise copying of data is allowed.
- If, as a parameter, an object is passed by value and the default member-wise copying of data is allowed, it will lead to a shallow copying of the data.

In both cases, to force each object to have its own copy of the data, we must override the definition of the copy constructor provided by the compiler; that is, we must provide our own definition of the copy constructor. This is usually done by putting a statement that includes the copy constructor in the definition of the class and then writing the definition of the copy constructor. Then, whenever the copy constructor needs to be executed, the system would execute the definition provided by us, not the one provided by the compiler. Therefore, for the class ptrMemberVarType, we can overcome this shallow copying problem by including the copy constructor in the class ptrMemberVarType. Example 12-8 illustrates this.

The copy constructor automatically executes in three situations (the first two are described previously).

- When an object is declared and initialized by using the value of another object
- When, as a parameter, an object is passed by value
- When the return value of a function is an object

Therefore, once the copy constructor is properly defined for the class ptrMemberVarType, both objectOne.p and objectThree.p will have their own copies of the data. Similarly, objectOne.p and paramObject.p will have their own copies of the data, as shown in Figure 12-21.

![](img/aa84ba351d82a9d82a66bc1df372151c_897_0.png)

FIGURE 12-21 Pointer member variables of objects objectOne and paramObject with their own data
