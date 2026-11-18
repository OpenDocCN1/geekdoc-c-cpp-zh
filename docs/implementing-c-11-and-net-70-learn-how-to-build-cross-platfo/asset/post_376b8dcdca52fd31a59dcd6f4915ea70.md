
```
public IEnumerable<Customer> GetCustomers()
{
    return customers;
}
```

```
public IEnumerable<Customer> GetCustomers(string nameMatch)
{
    return customers.Where(c => c.Name.Contains(nameMatch));
}
}
```

This class implements the interface we have defined earlier, as there is a colon followed by the interface name after the class name. In C#, the colon is used in this context as an implementation or inheritance operator.

You may have also noticed that the class has internal as its access modifier rather than public. There is a difference between the two. While the public access modifier makes an object visible to every other object, both inside your project and in any project that references your project, the internal modifier restricts visibility to only those objects that exist inside the same project. While implementing interfaces, you can go from a lower restriction level to the higher one, but not the other way around. And this is demonstrated in our example by having a public interface getting implemented by an internal class.

Next, we have a private read-only list of Customer objects. When we use a read-only modifier, the value of the field can only be instantiated as the field gets declared or inside the object's constructor. We cannot assign a new value to this field later.

After this, we just provide complementation for all of the members that we have previously defined in the interface. Please note that we have some duplicate method names. But this is OK, as they have different signatures. A method signature is defined by the combination of the name, the return data type, and the input parameters. Being able to define methods with the same name and the same data type but different parameters is known as polymorphism.

So, we are implementing the following interface members:

- **Count:** It returns the current count of customers list.
- **AddNewCustomer(Customer customer):** It accepts a Customer object as an input parameter and adds it to the customer list.
- **GetCustomer(int id):** It retrieves a single Customer entry based on the id input parameter.
- GetCustomer(string name): It retrieves a single Customer object by name.
- GetCustomers(): It returns all entries from the customer's list.
- GetCustomers(string nameMatch): It returns only those entries from the customers list that contain a specific pattern in the name.

The latter two methods demonstrate how we can return a concrete implementation where the return type was defined as an interface. The return type for both of these methods is IEnumerable. But we are returning List. We can do it because the List data type happens to implement IEnumerable.

## Modifying the entry point of the app

Next, we will replace the content of our Program.cs file. We will start by deleting the existing content from it. And then, we will add the following code: using BasicConsoleApp;

```
// Creating a repository
var customerRepository = new CustomerRepository();

// Creating Customer objects
var customer1 = new Customer("John Smith");
var customer2 = new Customer("David Smith");
var customer3 = new Customer("Gary Rogers");
```

So, since Program.cs class does not have any namespace definition, and we need to import the namespace of the objects that we have just created. To do so, we are applying using a statement followed by the namespace name.

Then we create an instance of CustomerRepository object and store it in customerRepository variable. After this, we create three instances of Customer object and store them in named variable. A variable is a temporary data storage in memory. It is normally defined by the var keyword. However, you can also provide an explicit data type instead of using this keyword. However, using var is recommended for most situations.

We will then add the following code, where we modify the data in some Customer objects and then insert them all into the customerRepository:

```
// Applying additional data
customer1.Age = 30;
customer2.Age = 21;
```

```
// Adding customers to the repository
customerRepository.AddNewCustomer(customer1);
customerRepository.AddNewCustomer(customer2);
customerRepository.AddNewCustomer(customer3);
```

Finally, we will add the following code to our file, where we will be trying out different methods of extracting Customer object instances from the CustomerRepository:

```
// Extracting data from the repository
Console.WriteLine("The following data has been obtained while iterating through all customers:");

foreach (var customer in customerRepository.GetCustomers())
{
    Console.WriteLine($"""
    Customer Id: {customer.Id},
    Customer Name: {customer.Name},
    Customer Age: {customer.Age}

    """);
}
```

```
// Extracting filtered data
Console.WriteLine("The following data has been obtained while iterating through customers while filtering by 'Smith' in name:");

foreach (var customer in customerRepository.GetCustomers("Smith"))
{
    Console.WriteLine($"""
    Customer Id: {customer.Id},
    Customer Name: {customer.Name},
    Customer Age: {customer.Age}

    """);
}
```

```
// Extracting a single customer by name
Console.WriteLine("The following data was returned for David Smith:");
var specificCustomer = customerRepository.GetCustomer("David Smith");

Console.WriteLine($"""
Customer Id: {specificCustomer.Id},
Customer Name: {specificCustomer.Name},
Customer Age: {specificCustomer.Age}

""");
```

And this example showcases another new language feature that has been added to C# 11, which is multi-line string literals. If you wrap your string value up in triple double-quote symbols, then anything you write inside of it will be treated as a literal character rather than a special C# character. But you can still combine it with interpolated string feature if you place a $ dollar sign at the beginning of it. This will allow you to insert data from your code into the string. To do so, you need to wrap your code in curly braces inside the string.

We can now launch our application, which we can do either by right-clicking on the IDE and selecting Run option or by executing the following command inside the project folder:
dotnet run

We should be expecting to see the following result:

![](img/265a42bff2d6586a2228a1507e329219_45_0.png)

Figure 1.11: The output of our application

As we can see here, the age of Gary Rogers is 0. This is because we have not explicitly set this age for this specific customer. It was just initialized to the default value of its data type, which happens to be 0. And this has proven that the mechanism of auto-initializing struct properties to their default values has worked.

Next, we will briefly recap the fundamentals of C# and its inbuilt data types. If you are just starting your journey to become a C# programmer, links to various online documentation sources will also be provided, so you can study the fundamentals of the C# syntax in more detail.

## C# 11 basics and inbuilt data types

Many C# language features have existed since the initial version of the language and many of these are still relevant. However, over time, C# has evolved, and some of the old functionality became obsolete because better ways of doing things were invented. There are also some parts of the language that have changed their paradigm. For example, the string data type used to be a value type, which means that if you use it as a parameter, it is only the value of it that gets passed. So, if the parameter gets modified inside the method that it was passed into, the original string variable would not get modified. But since C# 10, the string is now a reference type. This means that when it gets passed as a parameter, modifications made to the parameter inside the method that it is being passed into will cause these modifications to be applied to the original variable.

There are still various ways of applying old behavior to the parts of the language where the behavior has been changed. Also, the old ways of doing things are still available in the language to make it backward-compatible with the older versions. But in our examples, we will focus purely on how things work in C# 11. We will start by listing all inbuilt data types.

## Inbuilt data types

Inbuilt data types are the types of data that are supported by the language out of the box. These are available in the language even without any additional libraries.

Each of the data types has a default value. So, if you are using a variable, field, or property of a particular type and you do not explicitly set a value to it, the default value will be used.

The data types in C# can also be categorized as either value or reference types. When you use a value type and pass a variable of this type into a method, then it will only be the value of this variable that will be passed to the method and not the variable itself (unless you explicitly choose to pass the variable by reference by using ref keyword). When you use a reference type and pass it to the method, it is the reference
