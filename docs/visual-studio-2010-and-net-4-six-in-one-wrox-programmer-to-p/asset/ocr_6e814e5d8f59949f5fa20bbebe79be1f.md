As you can see, Listing 3-3 contains five literals, and three of them are read-only having an Editable attribute with false value. This is intentional, because these literals are to define function values, and not to be edited by the user.

The Debug literal uses SimpleTypeName function to reduce the full type name according to the context where it is used. Should have a using clause for the System.Diagnostics namespace, the Debug name is used. Not having this using clause, the full System.Diganostics.Debug type name would be inserted before the WriteLine member invocation.

The className literal uses the ClassName function to be substituted by the name of the class where the snippet is being inserted.

The most compound part of the Listing 3-1 is the use of the cases literal that depends on the GenerateSwitchCases function. As you can see, this function's argument is another literal, enumExpr, which can be edited by the user.

After importing this snippet, you can use the loge shortcut to invoke it. Figure 3-15 shows how it was used within the Program class of a C# console application.

![](bbox=[0.14, 0.42, 0.76, 0.9])