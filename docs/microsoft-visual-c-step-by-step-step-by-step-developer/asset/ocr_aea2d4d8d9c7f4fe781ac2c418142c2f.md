# 12. Type the following command to build and run the application:

```
dotnet run
```

You'll see several messages while the .NET CLI tools download and install one or two additional libraries and a development certificate. At the end, you should see the text Hello World! This is the output from your program.

![](bbox=[0.18, 0.18, 0.89, 0.48])

# 13. Repeat the dotnet run command. This time, the .NET CLI tools don't need to download any libraries or certificates because they're already installed. Instead, you should see only the message Hello World!

The Hello World! application is quick and easy to write, but you had to add the project file to enable the .NET CLI tools to understand how to build and run the program. This approach is fine for simple applications, but more complicated systems can require significant configuration and correspondingly complex project files. For example, an application might require several different libraries, and the project file must specify the names of these libraries and where the .NET CLI tools should download them from. Fortunately, the .NET CLI can automate much of this complexity, or at least make it easier to manage.

In the next exercise, you'll create another version of Hello World!, but this time you'll get the .NET CLI tools to generate the project file for you.