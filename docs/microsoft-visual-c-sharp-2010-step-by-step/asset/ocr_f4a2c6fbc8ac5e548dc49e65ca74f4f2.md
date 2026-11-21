```
def GetNewCustomer(id, name, telephone):
    return Customer(id, name, telephone)
```

```
def GetCustomerDB():
    return CustomerDB()
```

The following code example shows a simple C# console application that tests these items. You can find this application in the \Microsoft Press\Visual CSharp Step By Step\Appendix\ PythonInteroperability folder under your Documents folder. It references the IronPython assemblies, which provide the language binding for Python. These assemblies are included with the IronPython download and are not part of the .NET Framework Class Library.

> Note This sample application was built using the version of IronPython that was current when the book went to press. If you have a later build of IronPython, you should replace the references to the IronPython and Microsoft.Scripting assemblies in this application with those provided with your installation of IronPython.

The static CreateRuntime method of the Python class creates an instance of the Python runtime. The UseFile method of the Python runtime opens a script containing Python code, and it makes the items in this script accessible.

> Note In this example, the script CustomerDB.py is located in the Appendix folder, but the executable is built under the Appendix\PythonInteroperability\PythonInteroperability\bin\ Debug folder, which accounts for the path to the CustomerDB.py script shown in the parameter to the UseFile method.

In this code, notice that the pythonCustomer and pythonCustomerDB variables reference Python types, so they are declared as dynamic. The python variable used to invoke the GetNewCustomer and GetCustomerDB functions is also declared as dynamic. In reality, the type returned by the UseFile method is a Microsoft.Scripting.Hosting.ScriptScope object. However, if you declare the python variable using the ScriptScope type, the code will not build because the compiler, quite correctly, spots that the ScriptScope type does not contain definitions for the GetNewCustomer and GetCustomerDB methods. Specifying dynamic causes the compiler to defer its checking to the DLR at runtime, by which time the python variable refers to an instance of a Python script, which does include these functions.

The code calls the GetNewCustomer Python function to create a new Customer object with the details for Fred. It then calls GetCustomerDB to create a CustomerDB object, and then invokes the storeCustomer method to add Fred to the dictionary in the CustomerDB object. The code creates another Customer object for a customer called Sid, and adds this customer to the CustomerDB object as well. Finally, the code displays the CustomerDB object. The Console.WriteLine method expects a string representation of the CustomerDB object.