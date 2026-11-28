13. Describe what will happen if you call the function of question 11 and pass it an array of char.

14. Describe what will happen if you call the function of question 11 and pass it an array of string.

# Find the Error

15. Each of the following declarations or code segments has errors. Locate as many as possible.

```
A) catch
{
    quotient = divide(num1, num2);
    cout << "The quotient is " << quotient << endl;
}
try (string exceptionString)
{
    cout << exceptionString;
}
}
```

```
B) try
{
    quotient = divide(num1, num2);
}
cout << "The quotient is " << quotient << endl;
catch (string exceptionString)
{
    cout << exceptionString;
}
}
```

```
C) template <class T>
T square(T number)
{
    return T * T;
}
}
```

```
D) template <class T>
int square(int number)
{
    return number * number;
}
}
```

```
E) template <class T1, class T2>
T1 sum(T1 x, T1 y)
{
    return x + y;
}
}
```

F) Assume the following declaration appears in a program that uses the SimpleVector class template presented in this chapter.
int <SimpleVector> array(25);

G) Assume the following statement appears in a program that has defined valueSet as an object of the SimpleVector class presented in this chapter. Assume that valueSet is a vector of ints, and has 20 elements.
cout << valueSet<int>[2] << endl;