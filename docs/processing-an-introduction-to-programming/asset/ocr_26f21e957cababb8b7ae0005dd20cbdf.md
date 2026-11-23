```
```java
for (int count = 1; count <= 5; count = count + 1)
{
   println(count);
}
```
```

When the variable used for counting is declared in the first line of a `for` statement, as it is in our current program, this counting variable cannot be used _outside_ that `for` statement.
The range of a program where a particular variable may be used is sometimes called the **scope** of that variable. The scope may be thought of as the "life span" of the variable: after we have moved beyond the range of the program where this variable may be used, this variable is no longer available for us to use. (We'll learn more about variable scope later in this book.) For example, in the following program, the count variable may only be used within the `for` statement in which it is declared.

```
```java
for (int count = 1; count <= 5; count = count + 1)
{
   println(count);
}
```
[Annotation: the scope where count may be used]
```

Now, let's try adding the following statement:

```
```java
for (int count = 1; count <= 5; count = count + 1)
{
   println(count);
}
println("Value of count when loop ends: " + count);
```
```

Processing underlines the reference to count in this added statement:

```
`println("Value of count when loop ends: " + count);`
```

Also, the following error message is displayed in the Message Area:

**The variable "count" does not exist**

This error results because the last statement attempts to use the variable `count` _outside_ the variable's scope, outside the range of the program where this variable can be used.

```
```java
for (int count = 1; count <= 5; count = count + 1)
{
   println(count);
}
println("Value of count when loop ends: " + count);
```
[Annotations: the scope where count may be used / outside the scope where count may be used]
```

Delete the statement that we just added. Save and close the ForCount program.