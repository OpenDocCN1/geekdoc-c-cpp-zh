Our **Customer** object has a constructor that accepts the name parameter of a type string. This allows the **Name** property to be given a value as soon as an instance of Customer is created. It also has two other properties: **Age** and **Id**. **Age** property is a short integer. By default, the value of it will be 0. And this demonstrates a new feature that has been added to C# 11. If any properties are not set in the constructor, then they will be automatically set to their default value, which, for the data type short, is 0. However, this only works for struct object types. Prior to C# 11, this would have thrown a compilation error, as all properties had to be given values before the code block inside the constructor executes.

The other property, Id, is a read-only property that cannot be changed after an instance of the object is created. It takes its value from the **randomId** field, which gets a random value assigned to it. And, as the field is private, it is not visible to anything outside this object. The other members of the object are all marked as public. This keyword at the beginning at an object member definition is known as an access modifier.

# Adding an interface and a class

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

Interfaces are not functional objects, so you cannot use them directly. They act like contracts for object definitions. An interface provides signatures for all public members that an object that implements the interface must have. Otherwise, the