
$str1 = "Joe Biden";
$str2 = "Sarah Palin";

### Example 5.12 Declaring string variables

As in other languages, the characters of a string are associated with integers called *indexes* that begin at 0 with the first character. The string `$str1` in Example 5.12 has 9 characters including the space. The indexes associated with those characters are shown in Table 5.10.

### Table 5.10 Indexes of characters of string $str1, value "Joe Biden"

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| character | J | o | e | | B | i | d | e | n |

You can access the individual characters of a string by writing the string's name followed by the index in square brackets. (This is the same syntax PHP uses for accessing elements of an array, seen later.) You can find out the number of characters in a string by passing it to the `strlen` function, one of many useful string manipulation functions in PHP. The last character of a string always has an index that is 1 less than the length of the string. Table 5.11 shows several expressions that access characters from `$str1`.

### Table 5.11 Index expressions

| Expression | Result |
|---|---|
| `$str1[0]` | "J" |
| `$str1[3]` | " " |
| `$str1[8]` | "n" |
| `strlen($str1)` | 9 |
| `$str1[strlen($str1) - 1]` | "n" |

You can mix strings and numbers, and PHP will convert the strings to numbers as needed. For example, `1 + "2"` produces the `int` value 3. PHP can also convert strings that begin with numbers, ignoring any characters that follow. For example, `"2 live crew" + 5` produces 7. If a string has no equivalent numeric value, 0 is used. For example, `1 + "hello"` produces 1.

### Table 5.12 String concatenation operator

| Operator | Description |
|---|---|
| . | string concatenation |

The `+` operator is always used for numeric addition in PHP, never to concatenate strings. PHP instead performs string concatenation using the `.` operator. The dot concatenation operator has the same precedence as `+` and `-`, so when a mixture of these operators is encountered, it is evaluated left to right. Table 5.13 shows several examples of string addition and concatenation.

### Table 5.13 String concatenation and addition

| Expression | Result |
| :--- | :--- |
| `1 + "2"` | `3` |
| `1 + "3 french hens"` | `4` |
| `1 . "2"` | `"12"` |
| `1 + "not a number"` | `1` |
| `1 + 3 + "5" + 7 + 9` | `25` |
| `1 . 3 . "5" . 7 . 9` | `"13579"` |
| `1 + 3 . "5" . 7 + 9` | `466` |
| `(1 + 3) . "5" . (7 + 9)` | `"4516"` |

PHP has a large number of functions for manipulating strings, which is no surprise since it is used so heavily for text processing. Table 5.15 shows a partial list, and there are many more functions not shown in the table. PHP has a bit of a “kitchen sink” approach, where lots of functions are added to the language as developers find them useful. Table 5.14 demonstrates several string functions.

As we mentioned in the previous section on math functions, the easiest way to find out the details about the parameters and other information for these string functions is to look them up on php.net by Googling for “php” plus the name of the function, or typing “php.net/functionname” in your browser’s address bar. You can visit http://php.net/strings to find a complete function list.

### Table 5.14 String function expressions

| Expression | Result |
| :--- | :--- |
| `strlen("Hello there!")` | `12` |
| `strtoupper("How are you?")` | `"HOW ARE YOU?"` |
| `str_replace("be", "B", "to be or not to be")` | `"to B or not to B"` |
| `trim(" hulk smash! ")` | `"hulk smash!"` |
| `strrev(strtolower("BOOYAH!"))` | `"!hayboob"` |
| `htmlspecialchars("<p>Wow!</p>")` | `"&lt;p&gt;Wow!&lt;/p&gt;"` |
| `ord("A")` | `65` |
| `chr(66)` | `"B"` |
| `sprintf("%s %08d", "hi", 90210)` | `" hi 00090210"` |

### Table 5.15 String functions

| Function | Description |
| :--- | :--- |
| strlen(s) | returns a string's length |
| strtoupper(s), strtolower(s) | capitalizes or lowercases a string |
| trim(s), ltrim(s), rtrim(s) | remove whitespace from edge(s) of a string |
| strstr(haystack, needle), strrchr(h, n) | searches a string (haystack) to see if it contains another string (needle) from beginning (strstr) or end (strrchr) |
| substr(s, start), substr(s, start, length) | sub-portion of a string specified by a start index and length |
| str_replace(s, from, to) | replaces all occurrences of one substring with another |
| explode(delim, s), implode(delim, a), str_split(s) | break apart a string into an array and put it back together |
| strcmp(s1, s2), strcasecmp(s1, s2) | compares two strings |
| str_shuffle(s) | randomly rearranges the letters in a string |
| strrev(s) | reverses a string |
| htmlspecialchars(s) | convert characters into HTML entity references for security |
| ord(c), chr(n) | convert between ASCII values and characters |
| str_pad(s, length) | pads a string up to a certain length |
| str_repeat(s, times) | produces a string from repetitions of another string |
| printf(format, ...) | prints a formatted string with C-style printf syntax |
| sprintf(format, ...), sscanf(f, format, ...) | returns formatted strings or reads data from a string |
| similar_text(s1, s2) | returns number of common characters between two strings |
| levenshtein(s1, s2) | returns edit distance between two strings (how many characters must be added/removed/changed to go from one to the other) |

## Interpreted Strings

PHP makes it easy to format strings containing variables' values with its interpreted strings. An *interpreted string* is one where variables' names can be written inside it, and those variables' values will be inserted into the string when the program runs. PHP strings enclosed in " quotation marks are automatically interpreted. (Strings enclosed in ' apostrophes are not interpreted.) For example, "hello, $user_name!" prints as

**interpreted string**
One with variables' values written directly inside it, and those values will be inserted as the program runs.

hello, billg! The variable may optionally be enclosed in {}, which is useful if you want to place the variable right next to other alphabetic characters in the string. Table 5.16 shows several examples of interpreted strings using the variables from Example 5.11 and the resulting printed output.

### Table 5.16 Interpreted strings

| Interpreted String | Appearance When Printed |
| :--- | :--- |
| "$user_name is $age years old." | billg is 16 years old. |
| '$user_name is $age years old.' | $user_name is $age years old. |
| "Happy $aget h birthday!" | Error: undefined variable $aget h |
| "Happy {$age}th birthday!" | Happy 16th birthday! |

Interpreted strings make it easy to build complex strings out of variables' values. This follows PHP's design philosophy of making text processing simple and convenient.

It's important to understand that PHP pages are stateless. That is, if you declare a variable in PHP code in your page, the variable is alive as the web server is building and displaying that page for a particular web request, and then it is discarded. The next time you view the page, or when some other user visits the same page later, the variable's value from past visits will not be remembered. If you want a long-lived state that persists on the server across multiple page loads or visits, we'll need to save the data into someplace such as a file. We'll discuss how to do this later in the chapter.

## 5.2.6 Comments

PHP supports three different syntaxes for comments. It has the expected C-like // single-line comment and /* ... */ multi-line comment, and also a second single-line comment style that begins with #. This comment style is used in several other languages such as many assembly languages and Perl. We prefer the brevity of the # comment style and will use it in our examples.

```
# single-line comment
// single-line comment
/*
multi-line comment
*/
```

### Example 5.13 Syntax template for comments

## 5.2.7 Boolean Logic

PHP's logical type is called boolean but may also be called bool. There are two boolean literal values: TRUE and FALSE. Their preferred capitalization is entirely uppercase, but they can be written in any case such as True or false. When printed or combined with other values, TRUE evaluates to 1, and FALSE evaluates to "" or 0. PHP's logical operators are shown in Table 5.18.

The == and != operators compare values while ignoring types. So an int can be equal to a float or string when comparing with ==. But the === and !== operators do consider types; === will only evaluate to TRUE if its operands are equivalent values of exactly the same type. All four of these operators work properly with strings and other built-in types, including arrays, but they do not perform deep comparisons on objects. Table 5.17 demonstrates this difference.
