line as the leading statement, except in the case of a function, class, or method name. This style is shown in the code that follows (and throughout the book).

```
```cpp
void someFunction()
{
    if (condition()) {
        cout << "condition was true" << endl;
    } else {
        cout << "condition was false" << endl;
    }
}
```
```

This style conserves vertical space while still showing blocks of code by their indentation. Some programmers would argue that preservation of vertical space isn't relevant in real-world coding. A more verbose style is shown below.

```
```cpp
void someFunction()
{
    if (condition())
    {
        cout << "condition was true" << endl;
    }
    else
    {
        cout << "condition was false" << endl;
    }
}
```
```

Some programmers are even liberal with use of horizontal space, yielding code like that in the following example.

```
```cpp
void someFunction()
{
    if (condition())
    {
        cout << "condition was true" << endl;
    }
    else
    {
        cout << "condition was false" << endl;
    }
}
```
```

Of course, we won't recommend any particular style because we don't want hate mail.

> When selecting a style for denoting blocks of code, the important consideration is how well you can see which block falls under which condition simply by looking at the code.