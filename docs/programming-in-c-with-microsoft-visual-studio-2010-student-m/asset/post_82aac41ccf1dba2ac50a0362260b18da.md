
## Using Generic Methods

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_225_0.png)

## Key Points

You use a generic method like any other method, except that you must provide type parameters in addition to other parameters. When you use a generic method, the compiler checks the types that you are using with the method to ensure that it is type-safe. For example, if you specify that you are using a string type and pass an integer to the method, the compiler will return an error as if you had attempted to pass the wrong parameter to a normal method.

The following code example shows how to invoke a generic method by specifying the type parameter.

```
// Generic method.
T PerformUpdate<T>(T input)
{
    T output = // Update parameter.
    return output;
}
...
```

```
// Generic method usage.
string result = PerformUpdate<string>("Test");
int result2 = PerformUpdate<int>(1);
```

When you compile an application that uses a generic method, the compiler generates versions of the generic method for each combination of type parameters that your application uses.

The following code example shows how the compiler converts the generic method from the previous code example to nongeneric methods.

```
// Compile time generated methods.
string PerformUpdate(string input)
{
    string output = // Update parameter.
    return output;
}

int PerformUpdate(int input)
{
    int output = // Update parameter.
    return output;
}
```

When the compiler compiles your application, it generates the equivalents of these methods to Microsoft intermediate language (MSIL); the compiler converts your generic method calls to calls to the concrete methods. You cannot call these methods directly.

Question: When you define a generic method, how many type parameters can you specify?

## Demonstration: Defining a Generic Delegate

In this demonstration, you will see how to:

- Define a custom generic delegate
- Create an instance of the generic delegate
- Create an instance of a generic delegate by using the Action generic delegate type
- Invoke the custom generic delegate instance and the Action generic delegate instance

## Key Points

In this demonstration, you will see how to:

- Define a custom generic delegate.
- Create an instance of the generic delegate.
- Create an instance of a generic delegate by using the Action generic delegate type.
- Invoke the custom generic delegate instance and the Action generic delegate instance.

## Demonstration Steps

- 1. Start Visual Studio.
- 2. Open the Module 12, Demo3 starter solution.
- 3. Open the Printer.cs file, and then review the Printer class.

The Printer class is a generic class that takes a single type parameter named DocumentType. The purpose of the class is to represent a printer that is capable of printing a specific type of document.

- 4. Uncomment the code that defines the DocumentAddingToQueueDelegate type. Note that the delegate includes a type parameter.
- 5. Uncomment the code that defines the DocumentAddingToQueue event. Note that the event uses the generic delegate that you defined in the previous step.
- 6. Uncomment the OnDocumentAddingToQueue method. This method is used to raise the event.
- 7. In the AddDocumentToQueue method, uncomment the code that raises the OnDocumentAddingToQueue event and uses the response to determine whether to add the item to the print queue.
- 8. Open the Program.cs file, and then review the Program class.
- 9. Uncomment the code that adds a handler for the OnDocumentAddingToQueue event, and uncomment the handler method. The handler method displays a message box and returns a value based on the response.
- 10. Run the application.
- 11. In the Reference Guide Printing dialog box, click OK.
- 12. In the Reference Guide Printing dialog box, click Cancel.
- 13. In the Reference Guide Printing dialog box, click OK.
- 14. When the application pauses, verify that only two documents have printed, because you canceled the second document.
- 15. Close the application.
- 16. Open the Printer.cs file.
- 17. Uncomment the DocumentPrintedEventArgs generic class, and explain how this class inherits from the EventArgs class and exposes a Document property. This will be used in an event that will notify subscribers that a document has been printed, and provide the document that printed as an argument.
- 18. Uncomment the code that defines the DocumentPrinted event by using the Action generic delegate. This event uses an instance of the Printer generic class and an instance of the DocumentPrintedEventArgs generic class as parameters.
- 19. Uncomment the **OnDocumentPrinted** method. This method raises the **DocumentPrinted** event.
- 20. In the **PrintDocuments** method, uncomment the code that calls the **OnDocumentPrinted** method. This raises the **DocumentPrinted** event whenever a document is printed.
- 21. Open the Program.cs file, and then review the **Program** class.
- 22. Uncomment the code that adds a handler for the **DocumentPrinted** event, and uncomment the handler method. The handler method displays a message box.
- 23. Run the application.
- 24. In the **Reference Guide Printing** dialog box, click **OK**.
- 25. In the **Reference Guide Printing** dialog box, click **Cancel**.
- 26. In the **Reference Guide Printing** dialog box, click **OK**.
- 27. When the application pauses, verify that only two documents printed, because you canceled the second document, and then press ENTER.
- 28. In the **Report Printed** dialog box, click **OK** three times.
- 29. When the application pauses, verify that only three documents printed.
- 30. Close the application.
- 31. Close Visual Studio.

**Question:** How does defining a generic delegate differ from defining a nongeneric delegate?

## Lab B: Building Generic Types

- Exercise 1: Defining a Generic Interface
- Exercise 2: Implementing a Generic Interface
- Exercise 3: Implementing a Test Harness for the BinaryTree Project
- Exercise 4: Implementing a Generic Method

Logon information

| Virtual machine | 10266A-GEN-DEV |
|---|---|
| User name | Student |
| Password | Pa$$w0rd |

**Estimated time: 40 minutes**

## Objectives

After completing this lab, you will be able to:

- Define a generic interface.
- Implement a generic interface.
- Develop a simple application to test a generic interface.
- Implement a generic method.

## Introduction

In this lab, you will build a generic collection type and write a generic method that can be used to populate an instance of this type.

## Lab Setup

For this lab, you will use the available virtual machine environment. Before you begin the lab, you must:

- Start the 10266A-GEN-DEV virtual machine, and then log on by using the following credentials:
- User name: Student
- Password: Pa$$w0rd

## Lab Scenario

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_232_0.png)

One of the devices that Fabrikam, Inc. produces captures a large amount of data and has to sort this data. You have been asked to design and build the software that can store the data that the device captures, and present it in an ordered manner as quickly as possible. The software must be able to store data of any type that supports valid comparisons.

The software implements an ordered binary tree, with methods that insert data into the appropriate place so that when the tree is traversed, the data is presented in a sorted order.

A binary tree is a recursive (self-referencing) data structure that can either be empty or contain three elements: a datum, which is typically referred to as the node, and two subtrees, which are themselves binary trees. The two subtrees are conventionally called the left subtree and the right subtree because they are typically depicted to the left and right of the node, respectively. Each left subtree or right subtree is either empty or contains a node and other subtrees. In theory, the whole structure can continue endlessly. The following image shows the structure of a small binary tree.
