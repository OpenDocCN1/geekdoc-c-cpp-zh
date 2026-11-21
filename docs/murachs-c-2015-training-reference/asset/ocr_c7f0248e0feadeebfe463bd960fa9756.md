# The syntax for coding a public method

```
public returnType MethodName([parameterList])
{
    statements
}
```

# A method that accepts parameters

```
public string GetDisplayText(string sep)
{
    return code + sep + price.ToString("c") + sep + description;
}
```

# An overloaded version of the GetDisplayText method

```
public string GetDisplayText()
{
    return code + ", " + price.ToString("c") + ", " + description;
}
```

# Two statements that call the GetDisplayText method

```
lblProduct.Text = product.GetDisplayText("\\t");
lblProduct.Text = product.GetDisplayText();
```

# How the IntelliSense feature lists overloaded methods

![](bbox=[0.152, 0.462, 0.523, 0.515])

# Description

+   - To provide other classes with access to a method, you declare it using the public access modifier. To prevent other classes from accessing a method, you declare it using the private access modifier.
+   - The name of a method combined with its parameters form the method’s *signature*. Although you can use the same name for more than one method, each method must have a unique signature.
+   - When you create two or more methods with the same name but with different parameter lists, the methods are *overloaded*. It’s common to use overloaded methods to provide two or more versions of a method that work with different data types or that supply default values for omitted parameters.
+   - When you type a method name followed by a left parenthesis, the IntelliSense feature adds the right parenthesis and displays the parameters expected by the method. If up and down arrows are displayed as shown above, you can click these arrows or press the up and down arrow keys to display each of the method’s overloaded parameter lists.

# Note

+   - Instead of using overloaded methods to supply default values for omitted parameters, you can use optional parameters. See chapter 6 for more information.