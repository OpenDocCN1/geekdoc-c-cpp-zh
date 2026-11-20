Recall that if a class has a destructor, the destructor automatically executes whenever a class object goes out of scope (see Chapter 10). Therefore, we can put the necessary code in the destructor to ensure that when objectOne goes out of scope, the memory created by the pointer p is deallocated. For example, the definition of the destructor for the class ptrMemberVarType is:

```
class ptrMemberVarType is:
ptrMemberVarType::ptrMemberVarType()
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

# Assignment Operator

This section describes the limitations of the built-in assignment operators for classes with pointer member variables. Suppose that objectOne and objectTwo are as shown in Figure 12-15.