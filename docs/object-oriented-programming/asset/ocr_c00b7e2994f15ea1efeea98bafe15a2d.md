```
};
class C: public A
{
public:
void display1()
{
cout << "Class C: Function display 1" << endl;
}
void display2()
{
cout << "Class C: Function display 2" << endl;
}
};

int main()
{
A *ptrObj;
PtrObj = new B;
ptrObj->display1();
PtrObj->display2();
PtrObj = new C;
PtrObj->display1();
PtrObj->display2();
return 0;
}
```

Output:

```
Class B: Function display 1
Class A: Function display 2
Class C: Function display 1
Class A: Function display 2
```

In Listing 75, class A has two virtual functions, display1() and display2(). The virtual function, display1(), is overridden by the derived classes, B and C, as both classes have their own display1() function. However, the display2() virtual function is overridden by the C derived class only.

Now, in the main() function, the PtrObj object of class A is created, which points out to the B class. The PtrObj object invokes the display1() function of class B and the display2() function of class A. This is because class B does not have the definition of the display2() function of its own. Next, the PtrObj object points out to the C class, then it invokes the display1() function of the C class and the display2() function of the A class, though the C class has its own the display2() function. This is because the pointer object invokes the display2() function of class A explicitly by using the :: operator.

# 2.11 I/O Flags and Formatting Operations

In a program, data input and output are two important processes that are used to accept input details and display the information after processing these details, respectively. The input and output functions, such as getchar(), putchar(), gets(), puts(), printf(), and scanf() are defined in stdio.h header file to perform I/O operations. C++ uses streams