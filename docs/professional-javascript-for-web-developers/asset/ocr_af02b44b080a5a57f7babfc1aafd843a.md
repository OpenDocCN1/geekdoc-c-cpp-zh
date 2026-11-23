# The localeCompare() Method

The last method is localeCompare(), which compares one string to another and returns one of three values as follows:

+   - If the string should come alphabetically before the string argument, a negative number is returned. (Most often this is -1, but it is up to each implementation as to the actual value.)
+   - If the string is equal to the string argument, 0 is returned.
+   - If the string should come alphabetically after the string argument, a positive number is returned. (Most often this is 1, but once again, this is implementation-specific.)

Here's an example:

```
var stringValue = "yellow";
alert(stringValue.localeCompare("brick"));   //1
alert(stringValue.localeCompare("yellow"));  //0
alert(stringValue.localeCompare("zoo"));     //-1
```

In this code, the string "yellow" is compared to three different values: "brick", "yellow", and "zoo". Because "brick" comes alphabetically before "yellow", localeCompare() returns 1; "yellow" is equal to "yellow", so localeCompare() returns 0 for that line; and "zoo" comes after "yellow", so localeCompare() returns -1 for that line. Once again, because the values are implementation-specific, it is best to use localeCompare() as shown in this example:

```
function determineOrder(value) {
    var result = stringValue.localeCompare(value);
    if (result < 0) {
        alert("The string 'yellow' comes before the string '" + value + "'.");
    } else if (result > 0) {
        alert("The string 'yellow' comes after the string '" + value + "'.");
    } else {
        alert("The string 'yellow' is equal to the string '" + value + "'.");
    }
}

determineOrder("brick");
determineOrder("yellow");
determineOrder("zoo");
```

By using this sort of construct, you can be sure that the code works correctly in all implementations.

The unique part of localeCompare() is that an implementation's locale (country and language) indicates exactly how this method operates. In the United States, where English is the standard language for ECMAScript implementations, localeCompare() is case-sensitive, determining that uppercase letters come alphabetically after lowercase letters. However, this may not be the case in other locales.