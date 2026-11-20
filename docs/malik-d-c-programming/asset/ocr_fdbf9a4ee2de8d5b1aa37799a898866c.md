+   c. Write a C++ code that inputs data from the standard input device into the array sales. (8)

+   d. Write a C++ code that deallocates the memory space occupied by the two-dimensional array to which sales points. (8)

+   31. What is the purpose of a copy constructor? (12)

+   32. Name two situations in which a copy constructor executes. (12)

+   33. Name three things that you should do for classes with pointer member variables. (12)

34. Suppose that you have the following classes, classA and classB:

```
class classA
{
public:
    virtual void print() const;
    void doubleNum();
    classA(int a = 0);

private:
    int x;
};
```

```
void classA::print() const
{
    cout << "ClassA x: " << x << endl;
}
```

```
void classA::doubleNum()
{
    x = 2 * x;
}
```

```
classA::classA(int a)
{
    x = a;
}
```

```
class classB: public classA
{
public:
    void print() const;
    void doubleNum();
    classB(int a = 0, int b = 0);

private:
    int y;
};
```

```
void classB::print() const
{
    classA::print();
}
```