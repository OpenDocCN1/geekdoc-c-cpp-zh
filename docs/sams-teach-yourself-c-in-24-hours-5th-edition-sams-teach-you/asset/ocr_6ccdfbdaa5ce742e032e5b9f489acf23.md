# LISTING 15.2 Continued

```
++value;
    return *this;
};

int main()
{
    Counter c;
    std::cout << "The value of c is " << c.getValue()
        << '\n';
    c.increment();
    std::cout << "The value of c is " << c.getValue()
        << '\n';
    ++c;
    std::cout << "The value of c is " << c.getValue()
        << '\n';
    Counter a = ++c;
    std::cout << "The value of a: " << a.getValue();
    std::cout << " and c: " << c.getValue() << '\n';
    return 0;
}
```

This program increments the Counter object several times and creates a second object, displaying the values:

```
The value of c is 0
The value of c is 1
The value of c is 2
The value of a: 3 and c: 3
```

On line 35, you can see that the increment operator is invoked on an object of the Counter class:

```
++c;
```

This is interpreted by the compiler as a call to the implementation of operator++ shown on lines 21–25. This member function increments the member variable value and then dereferences the this pointer to return the current object. Because it returns the current object, it can be assigned to the variable a in line 38.

If the Counter object allocated memory, it would be important to override the copy constructor. In this case, the default copy constructor works fine.

Note that the value returned is a Counter reference, thereby avoiding the creation of an extra temporary object. It is a const reference because the value is not changed by the function using the object.