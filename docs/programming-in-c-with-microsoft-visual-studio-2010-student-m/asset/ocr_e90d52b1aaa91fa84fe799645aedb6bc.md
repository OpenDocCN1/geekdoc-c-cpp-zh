# Best Practices When Defining and Using Properties

![](bbox=[0.203, 0.153, 0.865, 0.513])

# Key Points

Properties provide an excellent framework for exposing data from types you develop; however, if you do not use properties appropriately, you risk introducing bugs or simply exposing properties that enable consuming classes to perform undesirable behavior. You can mitigate the risks by following some best practices.

# Using Properties Appropriately

It would be easy to say you should always expose a property for every field in types that you develop; however, this is not necessarily good practice. You should carefully consider whether exposing a property is appropriate to the types of operations an application can perform on a data item.

For example, if you are developing a type to represent a bank account, a field in the class can represent the balance of the account. It may be tempting to provide a property that enables an application to read and write the account balance, but this does not reflect the real-world operations that a bank typically implements; a bank enables you to deposit some money to increase your balance and to take money out (subject to any necessary overdraft constraints) rather than letting you directly