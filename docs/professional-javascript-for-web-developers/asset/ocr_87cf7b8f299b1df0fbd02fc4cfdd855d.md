This property returns the number of 16-bit characters in the string. If a string contains double-byte characters, the length property may not accurately return the number of characters in the string.

# The Nature of Strings

Strings are immutable in ECMAScript, meaning that once they are created, their values cannot change. To change the string held by a variable, the original string must be destroyed and the variable filled with another string containing a new value, like this:

```
var lang = "Java";
lang = lang + "Script";
```

Here, the variable lang is defined to contain the string "Java". On the next line, lang is redefined to combined "Java" with "Script", making its value "JavaScript". This happens by creating a new string with enough space for 10 characters and then filling that string with "Java" and "Script". The last step in the process is to destroy the original string "Java" and the string "Script", because neither is necessary anymore. All of this happens behind the scenes, which is why older browsers (such as pre-1.0 versions of Firefox and Internet Explorer 6.0) had very slow string concatenation. These inefficiencies were addressed in later versions of these browsers.

# Converting to a String

There are two ways to convert a value into a string. The first is to use the toString() method that almost every value has. (The nature of this method is discussed in Chapter 5.) This method's only job is to return the string equivalent of the value. Consider this example:

![](bbox=[0.11, 0.54, 0.16, 0.6])

```
var age = 11;
var ageAsString = age.toString(); // the string "11"
var found = true;
var foundAsString = found.toString(); // the string "true"
```

The toString() method is available on values that are numbers, Booleans, objects, and strings. (Yes, each string has a toString() method that simply returns a copy of itself.) If a value is null or undefined, this method is not available.

In most cases, toString() doesn't have any arguments. However, when used on a number value, toString() actually accepts a single argument: the radix in which to output the number. By default, toString() always returns a string that represents the number as a decimal, but by passing in a radix, toString() can output the value in binary, octal, hexadecimal, or any other valid base, as in this example:

```
var num = 10;
alert(num.toString()); // "10*"
alert(num.toString(2)); // "1010*"
alert(num.toString(8)); // "12*"
alert(num.toString(10)); // "10*"
alert(num.toString(16)); // "a*"
```