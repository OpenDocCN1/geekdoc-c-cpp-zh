named WriteLine—it actually provides 19 different versions of this method. Each version of the WriteLine method can be used to output different types of data. (Chapter 3 describes overloaded methods in more detail.) Main should now look like this:

```
```
static void Main(string[] args)
{
    Console.WriteLine(
}
```
```

![](bbox=[0.14, 0.23, 0.17, 0.26])

> **Tip** You can click the up and down arrows in the tip to scroll through the different overloads of WriteLine.

+   5. Type a closing parenthesis, ), followed by a semicolon, ;.

Main should now look like this:

```
```
static void Main(string[] args)
{
    Console.WriteLine();
}
```
```

+   6. Move the cursor, and type the string “Hello World”, including the quotation marks, between the left and right parentheses following the WriteLine method.

Main should now look like this:

```
```
static void Main(string[] args)
{
    Console.WriteLine("Hello World");
}
```
```

![](bbox=[0.14, 0.6, 0.17, 0.63])

> **Tip** Get into the habit of typing matched character pairs, such as ( and ) and { and }, before filling in their contents. It’s easy to forget the closing character if you wait until after you’ve entered the contents.

# IntelliSense Icons

When you type a period after the name of a class, IntelliSense displays the name of every member of that class. To the left of each member name is an icon that depicts the type of member. Common icons and their types include the following:

| Icon | Meaning |
|---|---|
| [Icon] | method (discussed in Chapter 3) |
| [Icon] | property (discussed in Chapter 15, “Implementing Properties to Access Fields”) |