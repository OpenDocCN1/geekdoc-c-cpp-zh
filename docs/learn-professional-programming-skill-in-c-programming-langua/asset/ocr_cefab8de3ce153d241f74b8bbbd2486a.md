```
int main()
{
    //Declare a pointer variable from the BaseClass
    BaseClass *ptr;
    ChildClass ObjChild; //Declare an Object of the ChildClass

    //Assign address of the child class object to the pointer of the
    //Base Class
    ptr = &ObjChild;
    ptr->Func1(); //Call the member function Func1()
    getch();
    return 0;
}
```

When we run the above program then it invokes the member function Func1() of the child class because we declared the member function Func1() of the base class as a virtual with the keyword virtual and we assigned the memory address of the child class object to the pointer variable of the base class.

# ## Friend Function

A friend function is a function that is declared inside in a class members list but technically it is not a member function of the class. It is declared inside in a class with a keyword friend. A friend is a built-in keyword that is used to declare a friend function inside in a class. A friend function is used when we want to access the private and protected members of a class outside from the class where they are declared. The private members of a class are usually restricted inside in a class where they are declared and they are not accessible outside from the class body and the protected members of a class are restricted inside in a class where they are declared and inside in all the derived or child classes but a friend function has a special accessibility rights to access the private and protected members of a class outside from the class where they are declared. A friend function can be declared anywhere in the class body and it is not affected by the access modifiers but it is a good programming