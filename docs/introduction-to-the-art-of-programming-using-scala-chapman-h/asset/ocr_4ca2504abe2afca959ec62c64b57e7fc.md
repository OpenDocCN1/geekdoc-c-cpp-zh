```
* This function can be used to get Fibonacci numbers.
 *
 * @param n index of the Fibonacci number oyu want to calculate.
 * @return That Fibonacci number.
 */
 def fib(n:Int):Int = if(n<2) 1 else fib(n-1)+fib(n-2)
 }
```

Here we have a single object called MathFuncs with a single method called fib. Directly before the object declaration and the method declaration you see scaladoc comments. The first line in the comment should be the main thing you want people to know. In the case of methods, this is all that people will see unless they expand the view. After that you can put a full description. You can use HTML tags for formatting. You can also include code elements using triple curly braces. This is helpful if you want to demonstrate how something might be called.

The comment on the method includes two lines that start with @param and @return. These special tags are used to give extra information about calling that method. The @param tag is followed by the name of a parameter and a short description of that parameter. You should have one of these for each parameter the method takes. The @return tag should be followed by a description of what the method returns. Though not shown here, you can use @Tparam to describe any type of parameters that are in square brackets for a method or class.

When you installed Scala, you got a number of other programs that are in the bin subdirectory of the install. One of these is called scaladoc. You can use scaladoc -help to see how this command is used. In the simplest usage, you follow it by all the files you want to generate web pages for. Doing this on the program above results in figure 17.8. As you can see, this looks just like the API for Scala.

There are many other tags and options for scaladoc, but this has covered the most significant ones. You should get into the habit of adding scaladoc comments for the types you declare and the non-private members and methods inside of them.

# 17.4 End of Chapter Material

# 17.4.1 Summary of Concepts

+   • Integrated Development Environments, IDEs, are tools that pull the different parts of software development together. They often make coding easier and faster.

+   • Eclipse is a free, open source, multilanguage IDE that we will be using for the rest of this book. There is a Scala plug-in that you can install that will allow you to work with Scala.

+   - All code in Eclipse is organized into projects. You should create a project for each large grouping of code you work on.

+   - Code should be organized packages so that related pieces of code are grouped together. Packages are typically represented as directories.

+   • The Concurrent Versions System, CVS, is a tool for keeping code consistent across multiple workspaces and developers. It is an older tool that comes by default with Eclipse. There are also plug-ins for newer tools such as Subversion and Git.