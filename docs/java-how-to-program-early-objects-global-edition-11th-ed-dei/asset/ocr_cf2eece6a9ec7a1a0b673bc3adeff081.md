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

# Exploring substring

Let's assume you want to create the new String "DAY"—a subset of the implicit variable $2's characters. For this purpose class String provides the overloaded method substring. First type "$2.s" and press Tab to auto-complete its the method's name:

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
Returns a string that is a substring of this string.The substring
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