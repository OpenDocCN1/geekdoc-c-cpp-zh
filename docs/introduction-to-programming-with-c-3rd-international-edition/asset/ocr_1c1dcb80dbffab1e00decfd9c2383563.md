```
{
    ...
    private:
    T elements[capacity];
    int size;
};
```

So, when you create a stack, you can specify the capacity for the array. For example,
Stack<string, 500> stack;
declares a stack that can hold up to 500 strings.

static members

**Note**
You can define static members in a template class. Each template specialization has its
own copy of a static data field.

# **12.9** Do you have to use the template prefix for each function in the class definition? Do you have to use the template prefix for each function in the class implementation?

# **12.10** What is wrong in the following code?

```
template<typename T = int>
void printArray(const T list[], int arraySize)
{
    for (int i = 0; i < arraySize; i++)
    {
        cout << list[i] << " ";
    }
    cout << endl;
}
```

# **12.11** What is wrong in the following code?

```
template<typename T>
class Foo
{
public:
    Foo();
    T f1(T value);
    T f2();
};

Foo::Foo()
{
    ...
}

T Stack::f1(T value)
{
    ...
}

T Stack::f2()
{
    ...
}
```

# **12.12** Suppose the template prefix for the Stack class is

```
template<typename T = string>
```