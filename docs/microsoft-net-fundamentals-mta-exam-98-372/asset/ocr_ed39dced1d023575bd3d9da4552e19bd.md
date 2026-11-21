+   a. Nothing. As soon as the administrator modifies and saves the configuration file, the application will automatically use the new warehouse name.
+   b. Recompile the application
+   c. Restart the ASP.NET process
+   d. Close the application and restart the Web server

8. You are developing a Web application that processes orders. You need to store certain application parameters that can be configured without recompiling the application. Which of the following should you do? (Select all that apply)

+   a. Store the configuration in app.config file.
+   b. Store the configuration in web.config file.
+   c. Use the ConfigurationManager class to access the settings from the configuration file.
+   d. Use the WebConfigurationManager class to access the settings from the configuration file.

9. What will be the output of the following code?

```
int num = 5;
int den = 0;
try
{
    Console.WriteLine("First");
    int res = num/den;
    Console.WriteLine("Second");
}
catch(DivideByZeroException ex)
{
    Console.WriteLine("Third");
}
finally
{
    Console.WriteLine("Fourth");
}
Console.WriteLine("Fifth");
```

+   a. First
+   Second
+   Third
+   Fourth
+   Fifth
+   b. First
+   Third
+   Fourth
+   Fifth
+   c. First
+   Second
+   Third
+   Fourth
+   d. First
+   Third
+   Fifth