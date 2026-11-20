
which shows Math.PI's type and indicates that you can use Shift + Tab again to view the documentation. Doing so displays:

```
jshell> Math.PI
Math.PI#double
The double value that is closer than any other to pi, the ratio of
the circumference of a circle to its diameter.

jshell> Math.PI
```

and the next jshell> prompt shows the portion of the snippet you've typed so far.

## 25.7.5 Viewing a Class's Documentation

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

## 25.7.6 Viewing Method Overloads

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

When you Shift + Tab again to view the documentation, JShell shows you the first overload's documentation:

```
jshell> Math.abs(
int Math.abs(int a)
Returns the absolute value of an int value. If the argument is not
negative, the argument is returned. If the argument is negative,
the negation of the argument is returned.
.
.
.
<press space for next javadoc, Q to quit>
```

You can then press the space key to view the documentation for the next overload in the list, or you can press Q (or q) to return to the jshell> prompt showing the portion of the snippet you've typed so far.

## 25.7.7 Exploring Members of a Specific Object

The exploration features shown in Sections 25.7.1–25.7.6 also apply to the members of a specific object. Let's create and explore a String object:

```
jshell> String dayName = "Monday"
dayName ==> "Monday"
jshell>
```

To view the methods you can call on the dayName object, type "dayName." and press Tab:

```
jshell> dayName.
charAt() codePointAt(
codePointBefore() codePointCount() codePoints()
compareTo() compareToIgnoreCase(concat(
contains() contentEquals()
contentEquals() endsWith(
equals() equalsIgnoreCase() getBytes(
getClass() getClass() hashCode()
indexOf() indexOf() isEmpty()
intern() intern() matches(
lastIndexOf() length() offsetByCodePoints(
notify() notifyAll() replaceAll(
notify() notifyAll() replaceFirst(
regionMatches() replace() startsWith(
replaceFirst() split() subSequence(
regionMatches() split() substring(
subSequence() startsWith() toCharArray(
subSequence() substring() toLowerCase(
substring() toString() toUpperCase(
toLowerCase() trim() wait(
trim()
jshell> dayName.
```

### Exploring toUpperCase

Let's investigate the toUpperCase method. Continue by typing "toU" and pressing Tab to auto-complete the method's name:

```
jshell> dayName.toUpperCase(
toUpperCase(
jshell> dayName.toUpperCase(
```

Then, type Shift + Tab to view its parameters:

```
jshell> dayName.toUpperCase(
String String.toUpperCase(Locale locale)
String String.toUpperCase()
<press shift-tab again to see javadoc>
jshell> dayName.toUpperCase(
```

This method has two overloads. You can now use Shift + Tab to read about each overload, or simply choose the one you wish to use, by specifying the appropriate arguments (if any). In this case, we'll use the no-argument version to create a new String containing MONDAY, so we simply enter the closing right parenthesis of the method call and press Enter:

```
jshell> dayName.toUpperCase()
$2 ==> "MONDAY"
jshell>
```

### Exploring substring

Let's assume you want to create the new String "DAY"—a subset of the implicit variable $2's characters. For this purpose class String provides the overloaded method substring. First type "$2.s" and press Tab to auto-complete the method's name:

```
jshell> $2.substring(
substring(
jshell>
```

Next, use Shift + Tab to view the method's overloads:

```
jshell> $2.substring(
String String.substring(int beginIndex)
String String.substring(int beginIndex, int endIndex)
<press shift-tab again to see javadoc>
jshell> $2.substring(
```

Next, use Shift + Tab again to view the first overload's documentation:

```
jshell> $2.substring(
String String.substring(int beginIndex)
Returns a string that is a substring of this string. The substring
begins with the character at the specified index and extends to the
end of this string.
.
.
.
<press space for next javadoc, Q to quit>
```

As you can see from the documentation, this overload of the method enables you to obtain a substring starting from a specific character index (that is, position) and continuing through the end of the String. The first character in the String is at index 0. This is the version of the method we wish to use to obtain "DAY" from "MONDAY", so we can press Q to quit the documentation and return to our code snippet:

```
jshell> $2.substring(
```

Finally, we can complete our call to substring and press Enter to view the results:

```
jshell> $2.substring(3)
$3 ==> "DAY"
jshell>
```

## 25.8 Declaring Methods

> [Note: This section may be read after studying Chapter 6, Methods: A Deeper Look, and the preceding portions of Chapter 25.]

You can use JShell to prototype methods. For example, let's assume we'd like to write code that displays the cubes of the values from 1 through 10. For the purpose of this discussion, we're going to define two methods:

- Method displayCubes will iterate 10 times, calling method cube each time.
- Method cube will receive one int value and return the cube of that value.

### 25.8.1 Forward Referencing an Undeclared Method—Declaring Method displayCubes

Let's begin with method displayCubes. Start a new JShell session or /reset the current one, then enter the following method declaration:

```
void displayCubes() {
   for (int i = 1; i <= 10; i++) {
      System.out.println("Cube of " + i + " is " + cube(i));
   }
}
```

When you complete the method declaration, JShell displays:

```
|  created method displayCubes(), however, it cannot be invoked
|  until method cube(int) is declared
jshell>
```

Again, we manually added the indentation. Note that after you type the method body's opening left brace, JShell displays continuation prompts (...>) before each subsequent line until you complete the method declaration by entering closing right brace. Also, although JShell says “created method displayCubes()”, it indicates that you cannot call this method until cube(int) is declared. This is not fatal in JShell—it recognizes that displayCubes depends on an undeclared method (cube)—this is known as forward referencing an undeclared method. Once you define cube, you can call displayCubes.

### 25.8.2 Declaring a Previously Undeclared Method

Next, let's declare method cube, but purposely make a logic error by returning the square rather than the cube of its argument.

```
jshell> int cube(int x) {
...> return x * x;
...> }
|  created method cube(int)
jshell>
```

At this point, you can use JShell's /methods command to see the complete list of methods that are declared in the current JShell session:

```
jshell> /methods
|  displayCubes() void
|  cube(int) int
jshell>
```

Note that JShell displays each method's return type to the right of the parameter list.

### 25.8.3 Testing cube and Replacing Its Declaration

Now that method cube is declared, let's test it with the argument 2:

```
jshell> cube(2)
$3 ==> 4
jshell>
```

The method correctly returns the 4 (that is, 2 * 2), based on how the method is implemented. However, our method's purpose was to calculate the cube of the argument, so the result should have been 8 (2 * 2 * 2). You can edit cube's snippet to correct the problem. Because cube was declared as a multiline snippet, the easiest way to edit the declaration is using JShell Edit Pad. You could use /list to determine cube's snippet ID then use /edit followed by the ID to open the snippet. You also edit the method by specifying its name, as in:

```
jshell> /edit cube
```

In the JShell Edit Pad window, change cube's body to:

```
return x * x * x;
```

then press Exit. JShell displays:

```
jshell> /edit cube
|  modified method cube(int)
jshell>
```

### 25.8.4 Testing Updated Method cube and Method displayCubes

Now that method cube is properly declared, let's test it again with the arguments 2 and 10:

```
jshell> cube(2)
$5 ==> 8
jshell> cube(10)
$6 ==> 1000
jshell>
