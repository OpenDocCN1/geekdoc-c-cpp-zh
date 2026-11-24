+   - `s.lstrip()`
+   - `s.lstrip(chars)`
+   
+   This method returns a new version of string s in which white space (blanks, tabs, and newlines) is removed from the front (left end) of s. If an argument is provided, characters in the string chars are removed instead of white space.
+   
+   **Parameter:** `chars` A string specifying the characters to removed
+   
+   **Returns:** A new version of the string

+   - `s.replace(old, new)`
+   
+   This method returns a new version of string s in which every occurrence of the string old is replaced by the string new.
+   
+   **Parameters:** `old` The substring to be replaced
+   `new` The substring that replaces the old substring
+   
+   **Returns:** A new version of the string

+   - `s.rstrip()`
+   - `s.rstrip(chars)`
+   
+   This method returns a new version of string s in which white space (blanks, tabs, and newlines) is removed from the end (right end) of s. If an argument is provided, characters in the string chars are removed instead of white space.
+   
+   **Parameter:** `chars` A string specifying the characters to removed
+   
+   **Returns:** A new version of the string

+   - `s.split(sep, maxsplit)`
+   
+   This method returns a list of words from string s that are split starting from the right end of the string using substring sep as the delimiter. At most maxsplit + 1 words are made.
+   
+   **Parameters:** `sep` A substring specifying the separator used for the split
+   `maxsplit` The maximum number of splits
+   
+   **Returns:** A list of words that results from splitting the string

+   - `s.split()`
+   - `s.split(sep)`
+   - `s.split(sep, maxsplit)`
+   
+   This method returns a list of words from string s. If the substring sep is provided, it is used as the delimiter; otherwise, any white space character is used. If maxsplit is provided, then only that number of splits will be made, resulting in at most maxsplit + 1 words.
+   
+   **Parameters:** `sep` A substring specifying the separator used for the split
+   `maxsplit` The maximum number of splits
+   
+   **Returns:** A list of words that results from splitting the string

+   - `s.splitlines()`
+   
+   This method returns a list containing the individual lines of a string split using the newline character \n as the delimiter.
+   
+   **Returns:** A list containing the individual lines split from the string

+   - `s.startswith(substring)`
+   
+   This method determines whether string s begins with substring.
+   
+   **Parameter:** `substring` The substring to look for
+   
+   **Returns:** True if string s starts with substring, False otherwise