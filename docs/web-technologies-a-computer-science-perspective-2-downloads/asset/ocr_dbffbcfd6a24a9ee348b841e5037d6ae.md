In particular, in a JavaScript regular expression, the caret and dollar sign characters represent the beginning and end of a string, respectively. Thus, the argument represents any string in which the beginning of the string is immediately followed by three consecutive digits, the last of which is immediately followed by the end of the string. These characters can be used for other purposes as well. For example, if we removed the dollar sign from the argument to RegExp we obtain

```
var acTest = new RegExp(""\\d\\d\\d"");
```

which represents the set of all strings that begin with three digits.

JavaScript provides an alternate syntax for creating a RegExp instance that avoids the need to duplicate backslashes. As an example, the preceding declaration of acTest can be rewritten as

```
var acTest = /^\\d\\d\\d/;;
```

The expression on the right-hand side of the assignment is known as a regular expression literal. The scripting engine conceptually converts such an expression to a call to the RegExp() constructor, automatically escaping any backslash characters contained in the regular expression literal. Notice that it is still necessary to use the caret and/or dollar sign characters if you desire to override the RegExp() treatment of regular expressions. JavaScript regular expressions are normally written using this literal syntax.

Now that you know something about what regular expressions are and how they can be used in a JavaScript program, the remainder of this section will discuss several regular expression features that are frequently used in browser-based JavaScript programs. Refer to the ECMAScript reference (ECMA-262), particularly Section 15.10, for complete details.

The simplest form of regular expression is a character that is not one of the regular expression special characters, which are

+   ~ \ $ . * + ? ( ) [ ] { } |

For example, underscore (_) is not one of the special characters, so _ is the regular expression that represents the set of all strings that contain the underscore character. A special character is escaped by preceding it with a backslash. As an example, \$5 represents the set of strings that end with a dollar sign.

Another simple regular expression is the period (dot) ., which represents any character except for a line terminator. In other words, dot is the wildcard character in regular expressions. Escape code regular expressions, such as \d, similarly represent multiple characters. Table 4.10 lists all of the JavaScript escape codes representing multiple characters.

Simple regular expressions can be composed into more complex regular expressions using one of three types of operators. We've already seen an example of the first of these operators, concatenation. In general, the concatenation of two regular expressions represents the set of strings that consist of any string represented by the first regular expression concatenated with any string represented by the second expression. Thus,

```
^\\d\.\\w$
```