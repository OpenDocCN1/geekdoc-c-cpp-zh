the value of the string converted to an int. Let's review how that method works. In the following statement, assume number is an int variable:

```
number = int.Parse("100");
```

# Figure 6-19 A statement that calls the int.Parse method

![](bbox=[0.38, 0.19, 0.66, 0.27])

The part of the statement that reads int.Parse("100") is a call to the int.Parse method, with the string "100" passed as an argument. Figure 6-19 illustrates this part of the statement.
Notice that the call to the int.Parse method appears on the right side of an = operator. When the method is called, it returns an integer. The integer that is returned is assigned to the number variable, as shown in Figure 6-20.

# Figure 6-20 The int.Parse method returns a value

![](bbox=[0.38, 0.42, 0.66, 0.51])

# Writing Your Own Value-Returning Methods

You write a value-returning method in the same way that you write a void method, with two exceptions:

+   - You must specify a data type for a value-returning method. The value that is returned from the method must be of the specified data type.
+   - A value-returning method must have a return statement. The return statement causes a value to be returned from the method.

Here is the general format of a value-returning method definition in C#:

```
AccessModifier DataType MethodName(ParameterList)
{
    statement;
    statement;
    etc.
    return expression;
}
```

+   - AccessModifier is an access modifier such as private or public.
+   - DataType is the data type of the value that the method returns. We commonly call this the method's return type. For example, if the method returns an integer, the word int appears here. If the method returns a double value, then the word double appears here. Likewise, if the method returns a decimal value, the word decimal appears here.
+   - MethodName is the name of the method.
+   - ParameterList is an optional parameter list. If the method does not accept arguments, then an empty set of parentheses appears.