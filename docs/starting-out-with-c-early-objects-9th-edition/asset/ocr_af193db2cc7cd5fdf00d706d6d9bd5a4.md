# Checkpoint

5.1 How many lines will each of the following while loops display?

```
A) int count = 1;
while (count < 5)
{
 cout << "My favorite day is Sunday \n";
 count = count + 1;
}
```

```
B) int count = 10;
while (count < 5)
{
 cout << "My favorite day is Sunday \n";
 count = count + 1;
}
```

```
C) int count = 1;
while (count < 5);
{
 cout << "My favorite day is Sunday \n";
 count = count + 1;
}
```

```
D) int count = 1;
while (count < 5)
cout << "My favorite day is Sunday \n";
count = count + 1;
```

5.2 What will display when the following lines of code are executed?

```
int count = 1;
while (count < 10)
{
 cout << count << " ";
 count = count + 2;
}
```

# 5.2 Using the while Loop for Input Validation

> CONCEPT: The while loop can be used to create input routines that repeat until acceptable data is entered.

Chapter 4 introduced the idea of data validation and showed how to use an if statement to validate data that is entered by the user. However, the if construct can only catch one bad value. If the user enters a second bad value after being prompted to reenter the original one, it will not be checked.

The while loop solves this problem and is especially useful for validating input. If an invalid value is entered, a loop can require that the user reenter it as many times as necessary until an acceptable value is received. For example, the following loop asks for a number in the range of 1 through 100: