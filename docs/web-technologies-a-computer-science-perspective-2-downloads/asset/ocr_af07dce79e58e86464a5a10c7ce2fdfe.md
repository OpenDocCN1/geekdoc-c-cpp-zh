# TABLE 4.8 Some of the Methods Inherited by String Instances

| Method | Description |
| :--- | :--- |
| charAt(Number) | Return string consisting of single character at position (0-based) Number within this string. |
| concat(String) | Return concatenation of this string to String argument. |
| indexOf(String, Number) | Return location of leftmost occurrence of String within this string at or after character Number, or -1 if no occurrence exists. |
| replace(String, String) | Return string obtained by replacing first occurrence of first String in this string with second String. |
| slice(Number, Number) | Return substring of this string starting at location given by first Number and ending one character before location given by second Number. |
| toLowerCase() | Return this string with each character having a Unicode Standard lowercase equivalent replaced by that character. |
| toUpperCase() | Return this string with each character having a Unicode Standard uppercase equivalent replaced by that character. |

will output 5.63e+0. Finally,

```
// WrappedNumber.js (part 5)
window.alert(wrappedNumber.toString(2));
```

outputs 101.101, which is 5.625 represented in binary (base 2). This method can be used to output a number in any standard number base, including base 8 (octal) and base 16 (hexadecimal).

The Number object itself also provides properties Number.MIN_VALUE and Number.MAX_VALUE, which contain values that are the smallest and largest (in absolute value) numbers that can be represented in JavaScript.

Every String instance has a property named length, which is a Number value representing the number of characters in the internal string value. In addition, instances of String inherit a number of methods, including those shown in Table 4.8. Note that none of these methods change the value of the String instance on which they are called. Instead, they return a value that uses the instance's underlying String value as an input.

Finally, JavaScript's automatic type conversion allows you to apply String and Number inherited methods directly to primitive values of type String and Number, respectively. For example, the following is syntactically legal JavaScript that will output Str:

```
// slicestring.js
var primitiveString = "a String value";
window.alert(primitiveString.slice(2,5));
```

When the scripting engine encounters this code, it automatically wraps the String value contained in primitiveString within a String object instance, since the String value is being used where an Object value is expected (preceding a dot). Thus, the code given is a shorthand for