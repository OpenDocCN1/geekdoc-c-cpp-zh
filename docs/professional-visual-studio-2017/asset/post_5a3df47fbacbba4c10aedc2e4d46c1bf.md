
To avoid this issue you can use the IntelliSense suggestion mode. When IntelliSense is in suggestion mode, one member in the list will have focus but will not be selected by default. As you type, IntelliSense moves the focus indicator to the item that most closely matches the characters you typed, but it will not automatically select it. Instead, the characters that you type are added to the top of the IntelliSense list, and if you type one of the commit characters or press Space or Enter, the exact string that you typed is inserted into the editor window. Figure 7-8 shows an example of the problem that suggestion mode is designed to address. On the left side you can write a test for a new method called Load on the CustomerData class. The CustomerData class does not have a method called Load yet, but it does have a method called LoadAll.

![](img/4b094f2fedf2a850ca45ab75a3c83389_260_0.png)

### FIGURE 7-8

On the right side of Figure 7-8, you can type load followed by the open parenthesis character. IntelliSense incorrectly assumes that you wanted the LoadAll method and inserts it into the editor. To avoid this behavior you can turn on suggestion mode by pressing Ctrl+Alt+Space. Currently when you type Load, it appears at the top of the IntelliSense list. When you type the open parenthesis character, you get Load as originally intended (see Figure 7-9).

![](img/4b094f2fedf2a850ca45ab75a3c83389_260_1.png)

### FIGURE 7-9

> NOTE
> You can still make a selection from the IntelliSense list by using the arrow keys. Also, you can select the item that has focus in the member list by pressing the Tab key.
> NOTE
> IntelliSense remains in suggestion mode until you press Ctrl+Alt+Space again to revert back to completion mode.

## Stub Completion

In addition to word and phrase completion, the IntelliSense engine has another feature known as stub completion. This feature can be seen in Visual Basic when you create a function by writing the declaration of the function and pressing Enter. Visual Studio automatically reformats the line, adding the appropriate ByVal keyword for parameters that don't explicitly define their contexts, and also adding an End Function line to enclose the function code. Another example can be seen when editing an XML document. When you type the open tag of a new element, Visual Studio automatically puts the closing tag in for you.

Visual Studio 2017 takes stub completion an extra step by enabling you to do the same for interface and method overloading. When you add certain code constructs, such as an interface in a C# class definition, Visual Studio gives you the opportunity to automatically generate the code necessary to implement the interface. To show you how this works, the following steps outline a task in which the IntelliSense engine generates an interface implementation in a simple class:

- 1. Start Visual Studio 2017 and create a C# Windows Forms Application project. When the IDE has finished generating the initial code, open Form1.cs in the code editor.
- 2. At the top of the file, add a using statement to provide a shortcut to the System.Collections namespace:

```
using System.Collections;
```
- 3. Add the following line of code to start a new class definition:

```
public class MyCollection : IEnumerable
```
After you type the `IEnumerable` keyword, Visual Studio adds a red wiggly line underneath, indicating that there is an error.
- 4. Hover your mouse pointer over the `IEnumerable` keyword. In a moment, a light bulb indicator, along with a message (as shown in Figure 7-10), appears.

![](img/4b094f2fedf2a850ca45ab75a3c83389_262_0.png)

### FIGURE 7-10

The information area to the right of the light bulb describes the error that Visual Studio has detected. The details of this text depend greatly on the error. For this one, it basically indicates that you have declared that a class will implement an interface (`IEnumerable`) but have not yet implemented all the elements required by that interface.
- 5. Click either the drop-down arrow to the right of the light bulb or the Show Potential Fixes link in the text area. This reveals a list (see Figure 7-11) of how Visual Studio can fix the error. If you hover over the options, the text area on the right shows in more detail the changes that would be made by selecting the fix. In addition, you can preview the change or make the change across the document, the project, or the entire solution.

![](img/4b094f2fedf2a850ca45ab75a3c83389_263_0.png)

### FIGURE 7-11

- 6. Select the Implement Interface option, and Visual Studio 2017 automatically generates the rest of the code necessary to implement the minimum interface definition.

The light bulb is not only available while hovering over the source of the error. If the cursor is positioned on a line that has an error, the light bulb appears to the left of the code line, as illustrated in Figure 7-12. Clicking on the light bulb starts the same fixing process that is described in step 5.

![](img/4b094f2fedf2a850ca45ab75a3c83389_263_1.png)

### FIGURE 7-12

> NOTE
> Though generated properties and classes can be used as they are, when a method stub is generated, the body of the method will throw a NotImplementedException if it is executed.

Event handlers can also be automatically generated by Visual Studio 2017. The IDE does this much as it performs interface implementation. When you write the first portion of the statement (for instance, myBase.OnClick +=), Visual Studio gives you a suggested completion that you can select simply by pressing Tab.

## Generate From Usage

Rather than generating code from a definition that already exists, sometimes it is more convenient to generate the definition of a code element from the way you have used it. This is especially true if you practice test-driven development, where you write tests for classes that have not been defined yet. It would be convenient to generate the classes from the tests themselves, and this is the purpose of the Generate From Usage feature in C# and Visual Basic.

To understand how you might use this in practice, the following steps outline the creation of a simple Customer class by writing some client code that uses it, and then generating the class from that usage:

- 1. Start Visual Studio 2017 and create a C# Console Application project. When the IDE is ready, open the Program.cs file.
- 2. Update the Main method with the following code:

```
Customer c = new Customer
{
    FirstName = "Joe",
    LastName = "Smith"
};
Console.WriteLine(c.FullName);
c.Save();
```
- 3. You should see a red wiggly line underneath both instances of the class name Customer. Right-click one of them, and select Quick Actions and Refactorings from the context menu. This displays a set of data similar to what is shown in Figure 7-10. But in this case, when you click on the drop-down arrow, the options are more appropriate for creating the Customer class that is missing. Select the Generate class for 'Customer' in 'YourAppName' (in new file). This creates a new class in your project called Customer.cs. If you open Customer.cs, you'll see a class declaration that includes the FirstName and LastName automatic properties. Visual Studio will then discover that FullName and Save are not members of this class.
- 4. For the FullName member that does not exist, use the light bulb functionality to add it to the Customer class. Look at Customer.cs again, and note that Visual Studio has provided an implementation for you.
- 5. You can do the same for the Save method by right-clicking and selecting the Generate ‘Customer.Save’ option from the Quick Actions and Refactorings list.

> NOTE
> When you generate a method stub in this manner, you might notice that the method is always marked as being internal. The reason for this has to do with a “best practices” approach that Microsoft code-generator is taking. Specifically, it is giving the minimum access required for a method to be invoked from the call site. An internal method can be called from within the assembly but is not accessible from outside the assembly. This meets the security best practice of “least privilege.”

If the undefined code that you want to generate is a type, you have the option to Generate Class or Generate New Type. If you select Generate New Type, the Generate Type dialog displays (see Figure 7-13). This dialog gives you more options to configure your new type, including class, enumeration, interface, or structure; if the new type should be public, private, or internal; and where the new type should go.
