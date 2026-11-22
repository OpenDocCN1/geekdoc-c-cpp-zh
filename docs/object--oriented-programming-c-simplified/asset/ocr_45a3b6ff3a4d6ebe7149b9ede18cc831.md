```
ostream & DS(ostream & mycout)
{
    mycout << " * ";
    return mycout;
}

void main( )
{
    clrscr( );
    cout << "Before Applying manipulator";
    endl(cout);
    cout << "HELLO";
    endl(cout);
    cout << "After applying own manipulator";
    endl(cout);
    cout << DS << "HELLO" << DS;
    getch( );
}
```

OUTPUT :
Before Applying manipulator
Hello
After applying own manipulator
HELLO

EXPLANATION : In the program the following given statements just used to print “hello”

```
cout << "Before Applying manipulator";
endl(cout);
cout << "HELLO";
```

![](bbox=[0.25, 0.74, 0.75, 0.89])