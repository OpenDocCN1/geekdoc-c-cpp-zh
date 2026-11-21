
## How to document your classes

In this topic, you'll learn how to add documentation to your classes. This can make it easier for other programmers to use your classes.

## How to add XML documentation to a class

As you already know, you can add general comments to any C# program by using comment statements that begin with a pair of slashes. You can also use a documentation feature called XML documentation to create documentation for the classes and class members you create. XML documentation can make your classes easier for other programmers to use by providing information about the function of the class and its members. Then, this information appears in screen tips that are displayed when you work with the class in Visual Studio.

Figure 16-4 shows how to add XML documentation to a class. Although XML documentation is based on XML syntax, you don't have to know much about XML to use it. As you can see, XML documentation lines begin with three slashes and appear immediately before the class or member they document.

The documentation for a class or member can contain one or more documentation elements. Each element begins with a start tag, such as <summary>, and ends with an end tag, such as </summary>. The contents of the element appear between the start and end tags. The table shown in this figure lists the most commonly used XML documentation elements.

The easiest way to create XML documentation is to type three slashes on the line that immediately precedes a class or class member. Then, Visual Studio automatically generates skeleton XML documentation for you. This includes whatever tags are appropriate for the class or member you're documenting. For example, if you type three slashes on the line before a method that includes a parameter list and has a return type, Visual Studio will generate a summary tag for the method, a param tag for each parameter, and a returns tag for the method's return value. You can then type descriptive information between these tags to complete the documentation for the class.

## Part of a Validator class that includes XML documentation

```
/// <summary>
/// Provides static methods for validating data.
/// </summary>
public class Validator
{
    public Validator()
    {
    }

    /// <summary>
    /// The title that will appear in dialog boxes.
    /// </summary>
    public static string Title = "Entry Error";

    /// <summary>
    /// Checks whether the user entered data into a text box.
    /// </summary>
    /// <param name="textBox">The text box control to be validated.</param>
    /// <returns>True if the user has entered data.</returns>
    public static bool IsPresent(TextBox textBox)
    {
        if (textBox.Text == "")
        {
            MessageBox.Show(textBox.Tag + " is a required field.", Title);
            textBox.Focus();
            return false;
        }
        return true;
    }
}
```

## XML elements you can use for class documentation

| Element | Description |
| :--- | :--- |
| `<summary>` | Provides a general description of a class, property, method, or other element. |
| `<value>` | Describes the value of a property. |
| `<returns>` | Describes the return value of a method. |
| `<param name="name">` | Describes a parameter of a method. |

## Description

- You can use special XML tags in C# source code to provide class documentation.
- An XML documentation line begins with three slashes. Each documentation element begins with a start tag, such as <summary>, and ends with an end tag, such as </summary>. You code the description of the element between these tags.
- If you type three slashes on the line immediately preceding a class or member declaration, Visual Studio automatically generates empty elements for you. Then, you just fill in the text that’s appropriate for each element.

## How to view the XML documentation

Once you add XML documentation, Visual Studio will use the XML documentation when it displays the screen tips that appear in the Visual Studio Code Editor window as shown in figure 16-5.

In the first example, when I typed the Validator class and a period, the IntelliSense feature displayed a list of the members of the Validator class. Then, I used the arrow keys to select the IsPresent method. When I did that, Visual Studio displayed a screen tip that included the signature of the IsPresent method along with the summary that’s provided by the XML documentation that’s shown in the previous figure.

In the second example, I selected the IsPresent method and typed its opening parenthesis. Then, Visual Studio displayed a screen tip that included the description of the TextBox parameter that’s provided by the XML documentation that’s shown in the previous figure.

## A screen tip that displays the documentation for a method

![](img/71238040e6ebdb807ff663de9d2d2b61_542_0.png)

## A screen tip that displays the documentation for a parameter

![](img/71238040e6ebdb807ff663de9d2d2b61_542_1.png)

## Description

- The XML documentation that you add to a class is also visible in the screen tips that are displayed in the Code Editor.

## How to create and use class libraries

So far, the classes you've seen have been created as part of a Windows Forms project. If you want to be able to use the classes you create in two or more projects, however, you'll want to store them in class libraries. Simply put, a class library consists of a collection of related classes. When you use a class library, you can use any of the classes in the library without copying them into the project.

## How class libraries work

Figure 16-6 illustrates the difference between using classes created within a Windows Forms project and classes created within a class library project. As you can see, classes that are created in a Windows Forms project must be included in every project that uses them. In contrast, classes that are created in a class library project exist separately from any project that uses them. Because of that, they are available to any project that has access to the class library.

One of the benefits of using class libraries is that the size of each project that uses them is reduced. That's because each project includes only a reference to the class library rather than the code for each class that it needs. Also, because the classes in a class library are already compiled, Visual Studio doesn't have to compile them every time you build the application. This results in faster compile times.

Another benefit of using class libraries is that they simplify maintenance. If you must make a change to a class that's in a class library, you can change the class without changing any of the applications that use the library. When you're done, the modified library is immediately available to the projects that use it.

But probably the main benefit of using class libraries is that they let you create reusable code. If you design your classes carefully and place them in a library, you can reuse them in other projects that require similar functions. In most cases, you'll use the classes directly. However, you can also use them as base classes for the new classes that you add to your projects.

## Two projects that use the Validator class

![](img/71238040e6ebdb807ff663de9d2d2b61_544_0.png)

## Two projects that access the Validator class via a class library

![](img/71238040e6ebdb807ff663de9d2d2b61_544_1.png)

## Description

- Class libraries provide a central location for storing classes that are used by two or more applications.
- When you store a class in a class library, you don’t have to include the class in each application that uses it. Instead, you include a reference to the class library in those applications.
- When you modify a class in a class library, the changes are immediately available to all applications that use the library.
- To create a class library, you develop a class library project. Then, when you build the project, Visual Studio creates a DLL file for the class library. It’s this DLL that you refer to from any application that needs to use the class library.
