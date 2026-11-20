+   - "F" This is a fixed point. Converts nan to NAN and int to INF, much like "f".
+   - "g" This is a general format. This method rounds the number to p significant digits and then displays the result in fixed-point or scientific notation, depending on the magnitude, with a precision of p >= 1. A precision of zero is considered to be the same as a precision of one.
+   - "n" Number. This is similar to "g", except it utilizes the buffer's locale to insert the proper amount of separator characters.
+   - none The same as "g".

The following are the many sorts of pointer presentations that are available:

| Type | Meaning |
| :--- | :--- |
| "p" | Format for a pointer. This is the default pointer format, and it can be omitted. |
| none | The same as "p". |

# FORMATTING FUNCTIONS

+   template <class ...Args>

```
string format(cstring_view format_str,
const Args&... args);
```

+   Effects: The method returns a string object created from the format string parameter format str, with each replacement field replaced with the character