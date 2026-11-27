```
cout << stuff << endl;
mess[stuff];
cout << stuff << endl;
return 0;
}

// Definition of function mess
void mess(char str[])
{
    int step = 0;
    while (str[step] != '\0')
    {
        if (str[step] == 'T')
            str[step] = 'D';
        step++;
    }
}
```

# 10.7 More About the C++ string Class

**CONCEPT:** Standard C++ provides a special data type for storing and working with strings.

![](bbox=[0.09, 0.58, 0.15, 0.63])

The string class is an abstract data type. This means it is not a built-in, primitive data type like int or char. Instead, it is a programmer-defined data type that accompanies the C++ language. It provides many capabilities that make storing and working with strings easy and intuitive.

# Using the string Class

The first step in using the string class is to #include the string header file. This is accomplished with the following preprocessor directive:

```
#include <string>
```

Now you are ready to define a string object. Defining a string object is similar to defining a variable of a primitive type. For example, the following statement defines a string object named movieTitle.

```
string movieTitle;
```

You assign a string value to the movieTitle object with the assignment operator, as shown in the following statement.

```
movieTitle = "Wheels of Fury";
```