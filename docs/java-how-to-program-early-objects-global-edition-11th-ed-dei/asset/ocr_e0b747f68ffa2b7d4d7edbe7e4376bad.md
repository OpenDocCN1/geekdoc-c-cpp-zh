which shows Math.PI's type and indicates that you can use Shift + Tab again to view the documentation. Doing so displays:

```
jshell> Math.PI
Math.PI#double
The double value that is closer than any other to pi, the ratio of
the circumference of a circle to its diameter.

jshell> Math.PI
```

and the next jshell> prompt shows the portion of the snippet you've typed so far.

# 25.7.5 Viewing a Class's Documentation

You also can type a class name then Shift + Tab to view the class's fully qualified name. For example, typing Math then Shift + Tab shows:

```
jshell> Math
java.lang.Math
<press shift-tab again to see javadoc>

jshell> Math
```

indicating that class Math is in the package java.lang. Typing Shift + Tab again shows the beginning of the class's documentation:

```
jshell> Math
java.lang.Math
The class Math contains methods for performing basic numeric operations such as the elementary exponential, logarithm, square root, and trigonometric functions. Unlike some of the numeric methods of
.
.
.
<press space for next page, Q to quit>
```

In this case, there is more documentation to view, so you can press the space key to view it or Q (or q) to return to the jshell> prompt showing the portion of the snippet you've typed so far:

```
jshell> Math
```

# 25.7.6 Viewing Method Overloads

Many classes have overloaded methods. When you press Shift + Tab to view an overloaded method's parameters, JShell displays the complete list of overloads, showing the parameters for every overload. For example, method Math.abs has four overloads:

```
jshell> Math.abs(
int Math.abs(int a)
long Math.abs(long a)
float Math.abs(float a)
double Math.abs(double a)
<press shift-tab again to see javadoc>

jshell> Math.abs(
```