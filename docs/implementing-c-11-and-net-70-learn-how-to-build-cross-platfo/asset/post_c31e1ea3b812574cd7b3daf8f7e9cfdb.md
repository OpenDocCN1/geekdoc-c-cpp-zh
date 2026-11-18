
The console argument is there to indicate that we are using the Console Application template. The -o parameter stands for output. This is where we put the name of our project.

After executing this command, you should have ended up with a folder inside the solution folder called BasicConsoleApp. Inside it, you will see two files: BasicConsoleApp.csproj and Program.cs. The file with the .csproj extension is the project file, which provides information about the project to the compiler. It contains various XML properties, including the .NET version. And, as long as you have version 7 of the SDK installed, it should be picked up automatically. Your project file should look like the following:

```
<Project Sdk="Microsoft.NET.Sdk">

<PropertyGroup>
<OutputType>Exe</OutputType>
<TargetFramework>net7.0</TargetFramework>
<ImplicitUsings>enable</ImplicitUsings>
<Nullable>enable</Nullable>
</PropertyGroup>
</Project>
```

The Program.cs file is the entry point into your application. It contains the C# code that will be executed first when the application is launched. By default, it will be just outputting Hello World! message into the console, as its content would be as follows:

```
// See https://aka.ms/new-console-template for more information
Console.WriteLine("Hello, World!");
```

You can now add this project to the solution. To do so, you need to navigate to your solution folder and execute the following command:

```
dotnet sln add BasicConsoleApp/BasicConsoleApp.csproj
```

## Creating an application via an IDE GUI

In our example, we will use Visual Studio 2022 on Windows. But the process will be very similar regardless of which IDE you will use. The GUI will look different. Some of the labels will be different. But the principles will be the same.

First, you will need to open an IDE and choose the option from the menu that will allow you to create a new project, as it is demonstrated in figure 1.7:

![](img/265a42bff2d6586a2228a1507e329219_37_0.png)

Figure 1.7: Creating a new project from Visual Studio 2022

Then you will need to select Console App as your project template, as per figure 1.8. But make sure you select the C# version of it, as this project template is also available in other languages.

![](img/265a42bff2d6586a2228a1507e329219_37_1.png)

Figure 1.8 Console App template in Visual Studio 2022

Then you will be taken through various screens where you will be asked to provide names for your project and solution and select the framework version (which should be .NET 7). The details of how different IDEs do it vary slightly. For example, this is what the naming screen looks like in Visual Studio 2022:

![](img/265a42bff2d6586a2228a1507e329219_38_0.png)

Figure 1.9: Naming your solution and your project

Then, if you just keep the default values in all remaining settings and follow the process till the end, both the solution and the project will be created for you, and the IDE will automatically open the solution. It should look similar to figure 1.10:

![](img/265a42bff2d6586a2228a1507e329219_38_1.png)

Figure 1.10: Solution opened in Visual Studio 2022

Now, since our solution is ready, we can start adding some useful functionality to it.

## .NET 7 project structure overview

To demonstrate .NET 7 project structure, we will add some meaningful capabilities to our application. The complete example can be found via the following URL:

https://github.com/fiodarsazanavets/a-complete-guide-to-implementing-csharp-11-and-dotnet7/tree/main/Chapter-01

## Adding a struct object

First, we will create a Customer.cs file inside our BasicConsoleApp project folder. The content of the file will be as follows:

```
namespace BasicConsoleApp;

public struct Customer
{
    public Customer(string name)
    {
        Name = name;
    }

    public string Name { get; set; }
    public short Age { get; set; }
    public int Id => randomId;

    private int randomId = (new Random()).Next();
}
```

Let us use this example to recap a basic C# syntax. We start our file with a namespace declaration statement. Namespaces in C# are used for modularization. If your object is said to work together, you assign them to the same namespace, and then you will be able to reference this namespace to be able to use the custom data types assigned to it.

In our example, the Customer data type that we have created is a struct. C# supports other object types, such as class and record. We will recap the differences between them shortly. But for now, we have chosen to use our object as a struct to demonstrate one of the latest C# 11 struct-specific features.

Our **Customer** object has a constructor that accepts the name parameter of a type string. This allows the **Name** property to be given a value as soon as an instance of Customer is created. It also has two other properties: **Age** and **Id**. **Age** property is a short integer. By default, the value of it will be 0. And this demonstrates a new feature that has been added to C# 11. If any properties are not set in the constructor, then they will be automatically set to their default value, which, for the data type short, is 0. However, this only works for struct object types. Prior to C# 11, this would have thrown a compilation error, as all properties had to be given values before the code block inside the constructor executes.

The other property, Id, is a read-only property that cannot be changed after an instance of the object is created. It takes its value from the **randomId** field, which gets a random value assigned to it. And, as the field is private, it is not visible to anything outside this object. The other members of the object are all marked as public. This keyword at the beginning at an object member definition is known as an access modifier.

## Adding an interface and a class

Next, we will add **CustomerRepository.cs** file to our project folder, and the first thing we will insert into this file is the following interface definition:

```
namespace BasicConsoleApp;

public interface ICustomerRepository
{
    int Count { get; }

    void AddNewCustomer(Customer customer);
    Customer GetCustomer(int id);
    Customer GetCustomer(string name);
    IEnumerable<Customer> GetCustomers();
    IEnumerable<Customer> GetCustomers(string nameMatch);
}
```

As before, we have added a namespace definition right at the top. Because we are using the same namespace as we used in our **Customer** struct, we do not need to import any additional namespace into our file. We have implicit access to any other object that uses the same namespace.

Interfaces are not functional objects, so you cannot use them directly. They act like contracts for object definitions. An interface provides signatures for all public members that an object that implements the interface must have. Otherwise, the code will not compile. This is why there is neither a body nor an access modifier in the interface members.

However, you can assign an interface as a return data type for fields, properties, methods, and variables. If you do so, then absolutely any object that implements this interface can be assigned to it. And we do have an example of this here. Both versions of our GetCustomers method have IEnumerable as their data type. IEnumerable is an in-built interface that is meant to be implemented by collections. And in our case, we will be able to return absolutely any concrete collection type as long as it implements this interface.

Next, we will add the following class definition to our file:

```
internal class CustomerRepository : ICustomerRepository
{
    private readonly List<Customer> customers;

    public CustomerRepository()
    {
        customers = new List<Customer>();
    }

    public int Count => customers.Count;

    public void AddNewCustomer(Customer customer)
    {
        customers.Add(customer);
    }

    public Customer GetCustomer(int id)
    {
        return customers.SingleOrDefault(c => c.Id == id);
    }

    public Customer GetCustomer(string name)
    {
        return customers.SingleOrDefault(c => c.Name == name);
    }
}
```
