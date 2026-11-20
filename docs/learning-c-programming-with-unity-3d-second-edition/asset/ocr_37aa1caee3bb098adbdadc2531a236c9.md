If you type in three slashes (/s) over a function, Visual Studio will automatically add in a summary comment. Like the other comments the summary comments are also collapsible. Visual Studio also recognizes many different forms of comment tags.

![](bbox=[0.281, 0.16, 0.703, 0.43])

When you add in a < the above automatic code completion pop-up dialog appears. You can add in description examples or other tags. This feature of Visual Studio demonstrates how important comments are in a well-written source file. Comments and comment tags have many different options. To avoid writing the rest of this book about comments I'll leave experimenting with the comment tags to you. They are important, but not essential, to learning how C# works.

# 3.15.4 Navigating in Code

![](bbox=[0.234, 0.58, 0.75, 0.71])

There are also clever ways to get around in a source file. Up at the top of the panel in Visual Studio is a handy drop-down menu which has a list item for every function in the class. You'll also notice an icon next to each listing.

Add in a public keyword before the void MyPublicMethod() function and the lock icon goes away. This indicates that the CleverComments() function is public. Selecting the item jumps the cursor to the beginning of the function. This comes in particularly handy when dealing with large source files which might have many different functions in them.

![](bbox=[0.32, 0.86, 0.68, 0.93])