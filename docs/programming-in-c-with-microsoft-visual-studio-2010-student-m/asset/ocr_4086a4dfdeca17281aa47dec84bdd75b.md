functions that are not members of a specific class. The following script includes a global function called GetNewCustomer that creates a new instance of the Customer class and returns it. The GetNewCustomer function takes three parameters that are passed to the constructor (the __init__ function) in the Customer class. The __init__ function uses these parameters to populate three fields called custID, custName, and custTelephone. The Customer class also defines a method called __str__ that returns a string representation of the object

Note: The __str__ method is similar to the ToString method in the .NET Framework and is called whenever a Python method attempts to print or display an object as a string.

```
class Customer:
    def __init__(self, id, name, telephone):
        self.custID = id
        self.custName = name
        self.custTelephone = telephone

    def __str__(self):
        return str.format("ID: {0}\tName: {1}\tTelephone: {2}",
                          self.custID, self.custName, self.custTelephone)

def GetNewCustomer(id, name, telephone):
    return Customer(id, name, telephone)
```

A C# application can call the GetNewCustomer function through the DLR and specify values for the customer ID, name, and telephone number. The DLR will marshal these arguments to the Python runtime and call the GetNewCustomer method. The Python runtime executes the GetNewCustomer method and creates the Customer object. When the GetNewCustomer function returns the reference to the Customer object, the DLR unmarshals this reference back to the C# application.

# Accessing the Runtime for a Dynamic Language

To invoke the GetNewCustomer method (or any other factory method) through the DLR, you must provide the DLR with information about the dynamic language that is invoked and the runtime binder to use. The techniques for achieving this depend on the implementation of the dynamic language and the binder.

If you use IronPython (an implementation of Python that is integrated into the .NET Framework and that is available on the CodePlex Web site), you can use the types in the IronPython.dll assembly to create an instance of the IronPython runtime by using the static CreateEngine method of the Python class. The