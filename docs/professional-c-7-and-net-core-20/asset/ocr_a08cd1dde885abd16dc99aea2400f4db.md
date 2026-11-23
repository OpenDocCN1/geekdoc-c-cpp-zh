```
{
    var service = new GreetingService();
    return service.Greet(name);
}
```

Let's have a look at the Main method of the Program class. Here, the HomeController is instantiated, the Hello method invoked, and the result is written to the console (code file NoDI/Program.cs):

```
static void Main()
{
    var controller = new HomeController();
    string result = controller.Hello("Stephanie");
    Console.WriteLine(result);
}
```

The program is working, and Hello, Stephanie is written to the console. What are the issues with that?

The HomeController and GreetingService are tightly coupled. It's not easy to replace the GreetingService in the HomeController for a different implementation. This GreetingService is a simple one that returns a string. In normal applications, you typically have a more complex scenario—for example, the greeting service might access an API service using HTTP requests, or it might access the database using Entity Framework. You might want to change the service used in one place instead of finding all the places where the service is used.

Also, when you create a unit test for the HomeController, the GreetingService is tested as well. With a unit test, you want to test just the functionality of the methods of a single class without using other dependencies. In the HomeController, the GreetingService cannot be easily replaced for unit tests. Technically it's possible to make replacements of the internal implementation of the GreetingService method for unit tests. With the Microsoft Fakes framework, it is possible to change the implementation of the method by replacing specific methods and properties of the GreetingService class. This change is defined with the unit test and happens only when the unit test runs: “faking” the original method by a different one. There are better ways to do this: by using dependency injection.

In the next section, you see how to change this implementation to use dependency injection.

> NOTE Entity Framework Core is covered in detail in Chapter 26, “Entity Framework Core.” Check Chapter 28, “Testing,” for more information on unit testing. API services are explained in Chapter 32, “ASP.NET Web API.”

# Using Dependency Injection

Let's make the HomeController independent of the implementation of the GreetingService. You can do this by creating the interface IGreetingService that defines the functionality needed by the HomeController (code file WithDI/IGreetingService.cs):

```
public interface IGreetingService
{
    string Greet(string name);
}
```

GreetingService now implements the interface IGreetingService (code file WithDI/GreetingService.cs):

```
public class GreetingService : IGreetingService
{
    public string Greet(string name) => $"Hello, {name}";
}
```