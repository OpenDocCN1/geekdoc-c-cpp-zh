```
a = 25; b = 3.24; c = a + b * - 35;
}
```

No error. Multiple C statements can be written in a single line.

(b) #include <stdio.h> int main()

```
{
int a = 35, float b = 3.24;
printf ("%d %f %d", a, b + 1.5, 235);
}
```

No error. The list being printed in printf() may contain variables, constants or expressions.

(c) #include <stdio.h> int main()

```
{
int a, b, c;
scanf ("%d %d %d", a, b, c);
}
```

Error. We should use & before each variable used in scanf().

(d) #include <stdio.h> int main()

```
{
int m1, m2, m3
printf ("Enter values of marks in 3 subjects:")
scanf ("%d %d %d", &m1, &m2, &m3)
printf ("You entered %d %d %d", m1, m2, m3)
}
```

Error. Semicolon should be present at the end of type declaration, printf() and scanf() statements.

[F] Attempt the following questions:

(a) Temperature of a city in Fahrenheit degrees is input through the keyboard. Write a program to convert this temperature into Centigrade degrees.

Program: