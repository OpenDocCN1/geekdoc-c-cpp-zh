# Avoiding Ambiguous Methods

+   1. The following methods are potentially ambiguous:

```
public static int Method1(int g)
public static int Method1(int g, int h)
```

+   2. The following methods are potentially ambiguous:

```
public static double Method2(int j)
public static void Method2(int k)
```

+   3. The following methods are potentially ambiguous:

```
public static void Method3(string m)
public static String Method3(String n)
```

The false statement is #1. Those methods are not ambiguous because they have different parameter lists. Their matching return types do not cause ambiguity.

# Using Optional Parameters

Sometimes it is useful to create a method that allows one or more arguments to be omitted from the method call. An optional parameter to a method is one for which a default value is automatically supplied if you do not explicitly send one as an argument. You make a parameter optional by providing a value for it in the method declaration. Only value parameters can be given default values; ref, out, and array parameters cannot have default values. Any optional parameters in a parameter list must follow all mandatory parameters.

For example, suppose you write a method that calculates either the area of a square or the volume of a cube, depending on whether two or three arguments are sent to it. Figure 8-17 shows such a method; notice the shaded default value provided for the third parameter. When you want a cube’s volume, you can pass three arguments to the method: length, width, and height. When you want a square’s area, you pass only two parameters, and a default value of 1 is used for the height. In this example, the height is a default parameter and is optional; the length and width, which are not provided with default values, are mandatory parameters. That is, at least two arguments must be sent to the DisplaySize() method, but three can be sent. In the program in Figure 8-17, calling DisplaySize(4, 6) has the same effect as calling DisplaySize(4, 6, 1). Figure 8-18 shows the execution of the OptionalParameterDemo program.