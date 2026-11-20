# TEXT HELPER

This file includes routines that make dealing with text easier.

+   - Loading this Helper
+   - Available Functions

# Loading This Helper

The following code is used to load this helper:

```
Syntax:
$this->load->helper( 'text' );
```

# Available Functions

The following functionalities are accessible:

+   - word_limiter($str, $limit = 100, $send_char = '&&#130;'])

# Parameters:

+   - $str (string): String to be entered
+   - $limit (int): Limit
+   - $send_char (string): Character's end

Returns: String with a word limit

Type of return: string

Reduces the length of a string to the specified amount of words