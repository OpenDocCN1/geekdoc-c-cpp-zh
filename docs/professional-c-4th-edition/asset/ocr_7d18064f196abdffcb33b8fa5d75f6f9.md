```
}
}
int main()
{
    try
    {
        f();
    } catch (const invalid_argument& e) {
        cout << "caught in main: " << e.what() << endl;
    }

    return 0;
}
```

This example produces the following output:

```
caught in f: Some exception
caught in main: Some exception
```

You might think you could also rethrow an exception using something like a “throw e;” statement; however, that’s wrong, because it can cause slicing of your exception object. For example, suppose f() is modified to catch std::exceptions, and main() is modified to catch both exception and invalid_argument exceptions:

```
void g() { throw invalid_argument("Some exception"); }

void f()
{
    try
    {
        g();
    } catch (const exception& e) {
        cout << "caught in f: " << e.what() << endl;
        throw; // rethrow
    }
}

int main()
{
    try
    {
        f();
    } catch (const invalid_argument& e) {
        cout << "invalid_argument caught in main: " << e.what() << endl;
    } catch (const exceptions& e) {
        cout << "exception caught in main: " << e.what() << endl;
    }

    return 0;
}
```

Remember that invalid_argument derives from exception. The output of this code is as you would expect:

```
caught in f: Some exception
invalid_argument caught in main: Some exception
```

However, try replacing the “throw;” line in f() with:

```
throw e;
```