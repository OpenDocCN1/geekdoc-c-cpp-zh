# Example:

```
```
$String = " String consisting of eleven
words. ";
$String = word_limiter($string, 5 );
```
```

The third parameter is a text suffix that can be appended. It inserts an ellipsis by default

+   - character_limiter($str, $n = 200[, $end_char = '&#8230;]])

# Parameters:

+   - $str (string): String to be entered
+   - $n (int): the total number of characters
+   - Send_char (string): Character's end

Returns: String with a character limit

Type of return: string

The character count may differ slightly from what you want since the string is truncated to the specified number of characters.

# Example:

```
```
$string = "String consisting of eleven
words. ";
$String = character_limiter($string, 20 );
```
```

The third parameter is an optional string suffix; the helper uses an ellipsis if none is specified.

+   - ascii_to_entities($str)