# Working with Blocks

A block is a group of one or more statements that's enclosed in braces. A block begins with an opening brace ({) and ends with a closing brace (}). Between the opening and closing braces, you can code one or more statements. Here's a block that consists of three statements:

```
{
    int i, j;
    i = 100;
    j = 200;
}
```

A block itself is a type of statement. As a result, any time the Java language requires a statement, you can substitute a block to execute more than one statement. In Book II, Chapter 4, you discover that the basic syntax of an if statement is this:

```
if ( expression ) statement
```

Here statement can be a single statement or a block. If you find this idea confusing, don't worry; it will make more sense when you turn to Book II, Chapter 4.

![](bbox=[0.12, 0.34, 0.2, 0.41])

You can code the braces that mark a block in two popular ways. One is to place both braces on separate lines and then indent the statements that make up the block. For example:

![](bbox=[0.12, 0.52, 0.2, 0.58])

```
if ( i > 0 )
{
    String s = "The value of i is " + i;
    System.out.print(s);
}
```

The other style is to place the opening brace for the block on the same line as the statement the block is associated with, like this:

```
if ( i > 0 ) {
    String s = "The value of i is " + i;
    System.out.print(s);
}
```

Which style you use is a matter of personal preference. I prefer the first style, and that's the style I use throughout this book. But either style works — and many programmers prefer the second style because it's more concise.