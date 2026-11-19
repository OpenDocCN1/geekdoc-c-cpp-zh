```
```cpp
try
{
    ...
}
catch (logic_error& ex)
{
    ...
}
catch (TriangleException& ex)
{
    ...
}
```
```

# (a) Wrong order

```
```cpp
try
{
    ...
}
catch (logic_error& ex)
{
    ...
}
catch (logic_error& ex)
{
    ...
}
```
```

# (b) Correct order

catch all exceptions

You may use an ellipsis (...) as the parameter of catch, which will catch any exception no matter what the type of the exception that was thrown. This can be used as a default handler that catches all exceptions not caught by other handlers if it is specified last, as shown in the following example:

```
```cpp
try
{
    Execute some code here
}
catch (Exception1& ex1)
{
    cout << "Handle Exception1" << endl;
}
catch (Exception2& ex2)
{
    cout << "Handle Exception2" << endl;
}
catch (...)
{
    cout << "Handle all other exceptions" << endl;
}
```
```

![](bbox=[0.18, 0.67, 0.24, 0.7])

16.8 Can you throw multiple exceptions in one throw statement? Can you have multiple catch blocks in a try-catch block?

16.9 Suppose that statement2 causes an exception in the following try-catch block:

```
```cpp
try
{
    statement1;
    statement2;
    statement3;
}
catch (Exception1& ex1)
{
}
catch (Exception2& ex2)
{
}
statement4;
```
```