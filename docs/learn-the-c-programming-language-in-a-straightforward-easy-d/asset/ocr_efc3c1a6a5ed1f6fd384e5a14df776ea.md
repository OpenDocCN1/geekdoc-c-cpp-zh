```
};
void MyClass::dosomething()
{
    std::cout << "Hello World from a class.";
}
```

Here we declared a member function inside the class and defined it outside the class. We can have multiple members functions in a class. To define them inside a class, we would write:

```
class MyClass
{
    void dosomething()
    {
        std::cout << "Hello World from a class.";
    }
    void dosomethingelse()
    {
        std::cout << "Hello Universe from a class.";
    }
};
```

# CHAPTER 23 CLASSES - INTRODUCTION

To declare members functions inside a class and define them outside the class, we would write:

```
class MyClass
{
    void dosomething();
    void dosomethingelse();
};
```

```
void MyClass::dosomething()
{
    std::cout << "Hello World from a class.";
}
```

```
void MyClass::dosomethingelse()
```