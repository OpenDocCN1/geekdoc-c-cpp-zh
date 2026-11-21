Tip. As with `if` statements, it's recommended that you always use a block with a `while` statement, even if the block contains only a single statement. This way, if you decide to add more statements to the body of the `while` construct later, it's clear that you should add them to the block. If you don't do this, only the first statement that immediately follows the Boolean expression in the `while` construct will be executed as part of the loop, resulting in difficult-to-spot bugs such as this:

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
}
    i++;
```

This code iterates forever, displaying an infinite number of zeros, because only the `Console.WriteLine` statement and not the `i++;` statement is executed as part of the `while` construct.

In the following exercise, you'll write a `while` loop to iterate through the contents of a text file one line at a time and write each line to a box in a form.

# To write a while statement

+   1. Using Microsoft Visual Studio 2022, open the **WhileStatement** solution, which is located in the **\\Microsoft Press\\VCSBS\\Chapter 5\\WhileStatement** folder in your **Documents** folder.

+   2. On the **Debug** menu, select **Start Debugging**.

Visual Studio 2022 builds and runs the application. The application is a simple text file viewer that you can use to select a text file and display its contents.

![](bbox=[0.19, 0.6, 0.69, 0.92])