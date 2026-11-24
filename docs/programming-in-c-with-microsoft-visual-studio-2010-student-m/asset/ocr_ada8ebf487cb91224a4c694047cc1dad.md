set the balance of your account. Consequently, it is more appropriate to provide Deposit and Withdraw methods.

When you design types in your application, you should remember to design those types to expose the functionality required for the specific application. You should not expose every field as a property unless there is a good reason for exposing the field.

# Do Not Implement Get Accessors With Side Effects

A get accessor should simply retrieve a value and return that value to the consuming application. When you implement a get accessor, retrieving the value should not impact the value or any other data stored by the type. The only exception to this rule is when you writing applications that must adhere to security restrictions. In this case, you can add logic to the get accessor to log access or to further restrict access according to business requirements.

# Use Naming Conventions

The convention when wrapping a field is to use a name that varies from the field only in the case of the initial letter. For example, a field called myData is typically encapsulated in a property called MyData. However, it is very easy to write code that calls itself recursively, such as in the following code example.

```
int myData;
public int MyData
{
    get
    {
        return MyData;
    }
    ...
}
```

The code will compile; however, there is a bug in this code. It will cause an infinite loop because the MyData property calls itself recursively. Bugs such as this can be difficult to spot. If you allow an application with a bug such as this to run for long enough, you will eventually get an OutOfMemoryException exception.

Question: When would you add logic to a get accessor that performs functionality other than to return the data?