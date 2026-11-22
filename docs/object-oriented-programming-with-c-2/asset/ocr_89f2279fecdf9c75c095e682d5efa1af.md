```
```cpp
fact(int n)
{
    if (n == 0)
    {
        cout << "fact = " << f;
        exit(1);
    }
    f *= n;
    fact::fact(-n);
}
}
```
```

```
```cpp
int main(void)
{
    fact h;
    clrscr();
    h.fact::fact(6);
    getch();
    return 0;
}
```
```

**Input-Output:**
Fact = 720

# Explanation

In Program 14.13, the class fact is defined with a member data f of int type, a constructor without any argument and a constructor with one argument of int type. The constructor without any argument assigns the value one to the member data f. The constructor with one argument is made recursive. The purpose of the constructor is to find out the factorial of an integer. As long as the member data n is > 0, the statements f *= n; and fact::fact(n--); get executed repeatedly. Note that the statement fact: fact(n--) ; involves a call to the constructor with int type argument with the actual argument one less than the previous value of n. Once n becomes zero, the value of f, which happens to be the factorial of n, will be displayed and the function is exited with the call to exit().

In the main(), h is declared to be an object of fact type with the declarative statement fact h;. Now, the constructor without any argument gets executed which sets the member data f of the object h to one. Then the constructor with one argument, which is defined to call itself recursively, is called explicitly by passing 6 as the actual value. On the completion of its execution, the constructor displays the factorial value of 6 and exits.

# 14.8 Calling Constructors and Destructors Explicitly

Just as we call the normal public member functions of classes explicitly with the objects of the classes or through pointers to objects, we can call public constructors and destructors too explicitly with the objects or through the pointers to objects. Program 14.14 illustrates this very fact.