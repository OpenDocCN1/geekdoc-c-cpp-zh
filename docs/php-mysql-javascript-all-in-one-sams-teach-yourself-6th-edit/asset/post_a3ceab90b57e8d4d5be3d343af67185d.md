
- Strings, such as "I like cheese". These consist of one or more characters of text. (Strictly speaking, these are String objects, which you'll learn about later in this chapter.)

- Objects, which are collections of properties. For example, a book object contains properties such as title, author, subject, and page_count. Those properties have values, such as "The Awesomeness of Cheese", "John Doe", "cheese", and 231.

- The null value, represented by the keyword null. This is the value of an undefined variable. For example, the statement document.write(fig) will result in this value (and an error message) if the variable fig has not been previously used or defined.

Although JavaScript keeps track of the data type currently stored in each variable, it doesn't restrict you from changing types midstream. For example, suppose you declared a variable by assigning it a value:

```
var total = 31;
```

This statement declares a variable called total and assigns it the value of 31. This is a numeric variable. Now suppose you changed the value of total:

```
total = "albatrosses";
```

This assigns a string value to total, replacing the numeric value. JavaScript will not display an error when this statement executes; it's perfectly valid, although it's probably not a very useful "total."

### NOTE

Although this feature of JavaScript is convenient and powerful, it can also make it easy to make a mistake. For example, if the total variable was later used in a mathematical calculation, the result would be invalid—but JavaScript does not warn you that you've made this mistake.

## Converting Between Data Types

JavaScript handles conversions between data types for you whenever it can. For example, you've already used statements like this:

```
document.write("The total is " + total);
```

This statement prints out the message such as "The total is 40". Because the document.write function works with strings, the JavaScript interpreter automatically converts any nonstrings in the expression (in this case, the value of total) to strings before performing the function.

This works equally well with floating-point and Boolean values. However, there are some situations in which it won't work. For example, the following statement will work fine if the value of total is 40:

```
average = total / 3;
```

However, the total variable could also contain a string; in this case, the preceding statement would result in an error.

In some situations, you might end up with a string containing a number and need to convert it to a regular numeric variable. JavaScript includes two functions for this purpose:

- `parseInt()`—Converts a string to an integer number
- `parseFloat()`—Converts a string to a floating-point number

Both of these functions will read a number from the beginning of the string and return a numeric version. For example, these statements convert the string "30 angry polar bears" to a number:

```
var stringvar = "30 angry polar bears";
var numvar = parseInt(stringvar);
```

After these statements execute, the numvar variable contains the number 30; the nonnumeric portion of the string is ignored.

> **NOTE**
>
> These functions look for a number of the appropriate type at the beginning of the string. If a valid number is not found, the function returns the special value NaN, meaning *not a number*.

## Using String Objects

You've already used several strings in the brief JavaScript examples found in previous chapters. Strings store a group of text characters, and their defining variables follow typical naming conventions mentioned earlier. As a simple example, this statement assigns the string This is a test to a string variable called stringtest:

```
var stringtest = "This is a test";
```

In the following sections, you'll learn a little more about the String object and see it in action in a full script.

### Creating a String Object

JavaScript stores strings as String objects. You usually don't need to worry about this piece of information—that your strings are in fact objects—but it will explain some of the common techniques you'll see when working with strings, which use methods (built-in functions) of the String object.

There are two ways to create a new String object. The first is the one you've already used, whereas the second uses object-oriented syntax. The following two statements create the same string:

```
var stringtest = "This is a test.";
stringtest = new String("This is a test.");
```

The second statement uses the new keyword, which you use to create objects. This tells the browser to create a new String object containing the text This is a test and then assigns it to the variable stringtest.

### Assigning a Value

You can assign a value to a string in the same way as any other variable. Both of the examples in the preceding section assigned an initial value to the string. You can also assign a value after the string has already been created. For example, the following statement replaces the contents of the stringtest variable with a new string:

```
var stringtest = "This is only a test.";
```

You can also use the concatenation operator (+) to combine the values of two strings. Listing 7.1 shows a simple example of assigning and combining the values of strings.

### LISTING 7.1 Assigning Values to Strings and Combining Them

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>String Text</title>
</head>
<body>
<h1>String Test</h1>
<script type="text/javascript">
var stringtest1 = "This is a test. ",
var stringtest2 = "This is only a test.",
var bothstrings = stringtest1 + stringtest2;
alert(bothstrings);
</script>
</body>
</html>
```

This script assigns values to two string variables, `stringtest1` and `stringtest2`, and then displays an alert with their combined value (the variable `bothstrings`). If you load this HTML document in a browser, your output should resemble what’s shown in Figure 7.1.

![](img/fd1a045802321d7c8ab685a617971216_200_0.png)

**FIGURE 7.1**
The output of the string sample script.

In addition to using the + operator to concatenate two strings, you can use the += operator to add text to a string. For example, this statement adds a period to the current contents of a string variable named sentence:

```
sentence += ".";
```

> **NOTE**
>
> The plus sign (+) is also used to add numbers in JavaScript. The browser knows whether to use addition or concatenation based on the types of data you use with the plus sign. If you use it between a number and a string, the number is converted to a string and concatenated.

### Calculating the String’s Length

From time to time, you might find it useful to know how many characters a string variable contains. You can do this with the `length` property of String objects, which you can use with any string. To use this property, type the string’s name followed by `.length`.

For example, stringtest.length refers to the length of the stringtest string. Here is an example of this property:

```
var stringtest = "This is a test.";
document.write(stringtest.length);
```

The first statement assigns the string This is a test. to the stringtest variable. The second statement displays the length of the string—in this case, 15 characters. The length property is a read-only property, so you cannot assign a value to it to change a string's length.

> NOTE
>
> Remember that although stringtest refers to a string variable, the value of stringtest.length is a number and can be used in any numeric expression.

### Converting the String's Case

Two methods of the String object enable you to convert the contents of a string to all uppercase or all lowercase:

- toUpperCase() —Converts all characters in the string to uppercase
- toLowerCase() —Converts all characters in the string to lowercase

For example, the following statement displays the value of the stringtest string variable in lowercase:

```
document.write(stringtest.toLowerCase());
```

Assuming that this variable contained the text This Is A Test, the result would be the following string:

this is a test

Note that the statement doesn't change the value of the stringtest variable. These methods return the upper- or lowercase version of the string, but they don't change the string itself. If you want to change the string's value, you can use a statement like this:

```
stringtest = stringtest.toLowerCase();
```

### Working with Substrings

In the short examples so far, you've worked only with entire strings. Like most programming languages, JavaScript also enables you to work with substrings, or portions of a string. You can use the substring method to retrieve a portion of a string, or the charAt method to get a single character. These are explained in the following sections.
