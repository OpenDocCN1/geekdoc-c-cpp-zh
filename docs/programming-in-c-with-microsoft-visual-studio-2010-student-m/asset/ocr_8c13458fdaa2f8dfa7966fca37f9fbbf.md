# Using the Select Extension Method with Anonymous Types

If you must return data from more than one property, you can generate an anonymous type. An anonymous type is a type without a name that the compiler automatically generates. The compiler implicitly creates the type, and the type does not require an explicit declaration that you would expect with a standard type, such as a class. As with any other type, you still use the **new** keyword to instantiate an instance, but then you provide a pair of braces that define the names of the fields and values that you want the type to contain. The compiler infers the types of those fields from the values that you provide.

The following code example shows you how to use the Select extension method to extract both the FirstName and LastName properties into an anonymous type and return an enumerable collection of this type. The code then iterates through the collection and displays the results.

> **Note:** In this example, the name of each field in the anonymous type matches the name of the field that is retrieved from the **Customer** type. However, you can give the fields in an anonymous type any valid identifier; they do not have to be the same as the field names in the underlying type.

```
var customerNames = customers.Select(cust => new { FirstName = cust.FirstName, LastName = cust.LastName }); foreach (var customer in customerNames) { Console.WriteLine("{0} {1}", customer.FirstName, customer.LastName); }
```

Note that in this example, you do not know the name of the type that the Select method returns, so the customerNames and customer variables are defined as var.

# Question: In the following code example, what does the employeeDetails array contain?

```
var employeeDetails = employees.Select(empl => empl.ID);
```