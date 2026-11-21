# Create a Script File

If you are writing more than a few lines of JavaScript for your pages, it is often a best practice to store this code in its own file. This keeps your view markup separate from your code. It also increases the likelihood that you may be able to write some reusable JavaScript.

You create a JavaScript code file as any text file using the .js extension. Visual Studio allows you to create a JavaScript file for your project by right-clicking the project in Solution Explorer and choosing File, New Item. You can store your JavaScript files anywhere in your solution. It is common to create a directory named src (for source) to do so.

To use a JavaScript file on a web page, you can again use the <script> tag. In this case you use the src attribute of <script> to indicate the location of the script you want to use. The following shows an example. Again, be sure to place this at the end of your HTML markup, before the closing </body> tag.

Click here to view code image

```
<script src="~/lib/jquery/jquery.js"></script>
```

Visual Studio is not required for anything we discuss in this section. You can create everything here in a standard .html page, edit it in Notepad, add your JavaScript, and open the page in a browser. Of course, Visual Studio makes it easier to write JavaScript; this includes IntelliSense for the language. JavaScript is also part of the ASP.NET Model-View-Controller (MVC) projects you write using Visual Studio.

# Writing JavaScript

JavaScript is not unlike C#. In fact, they both have their roots in Java. Hence, you will find many similarities—if you can read and write C#, you can read and write JavaScript. They both use brackets to group sections of code; end lines with semicolons; concatenate strings with +; use the logic operators && (and), || (or), ! (not); call properties and methods with dot notation; and use this as a keyword. The similarities continue from here: global and local scoping rules, switch statements, looping constructs (for...next, do...while), conditions (If...Else), objects with properties and methods, functions with parameters, events, comments, operators, variables, functions, and more.

JavaScript does simplify data types using only numeric, string, and Boolean for simple types. Of course, you can create complex objects that include these types (and other objects). JavaScript also simplifies collections using only an array. However, all these items pretty much work the same as they do in C#. In fact, take a look at the following two code segments: one C# and one JavaScript. Notice that they are essentially the same; the primary exception is that the C# code is written inside a class (in this case, a Console application with the Main() method). The JavaScript code is just script (a class definition is not required). The other difference is that C# requires a delegate for a lambda expression (findBike). JavaScript simplifies this by allowing you to assign the function to a variable. In general, however, you should be able to read and write using both languages with a few semantic differences.

# C#