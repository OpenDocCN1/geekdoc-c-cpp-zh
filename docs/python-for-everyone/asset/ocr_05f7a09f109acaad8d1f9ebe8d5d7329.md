Now apply the law to our shipping charge computation:
not (country == "USA" and state != "AK" and state != "HI")
is equivalent to
not (country == "USA") or not (state != "AK") or not (state != "HI")
Because two negatives cancel each other out, the result is the simpler test
country == "USA" or state == "AK" or state == "HI"
In other words, higher shipping charges apply when the destination is outside the United States or to Alaska or Hawaii.
To simplify conditions with negations of *and* or *or* expressions, it is usually a good idea to apply De Morgan's Law to move the negations to the innermost level.

# 3.8 Analyzing Strings

Use the `in` operator to test whether a string occurs in another.

Sometimes it is necessary to determine if a string contains a given substring. That is, one string contains an exact match of another string. Given this code segment,
name = "John Wayne"
the expression
"Way" in name
yields True because the substring "Way" occurs within the string stored in variable name. Python also provides the inverse of the `in` operator, not in:
if "" not in name:
    print("The name does not contain a hyphen.")
Sometimes we need to determine not only if a string contains a given substring, but also if the string begins or ends with that substring. For example, suppose you are given the name of a file and need to ensure that it has the correct extension.
if filename.endswith(".html"):
    print("This is an HTML file.")
The `endswith` string method is applied to the string stored in `filename` and returns True if the string ends with the substring ".html" and False otherwise. Table 6 describes additional string methods available for testing substrings.

| Operation | Description |
|---|---|
| `substring in s` | Returns True if the string s contains substring and False otherwise. |
| `s.count(substring)` | Returns the number of non-overlapping occurrences of substring in the string s. |
| `s.endswith(substring)` | Returns True if the string s ends with the substring and False otherwise. |
| `s.find(substring)` | Returns the lowest index in the string s where substring begins, or -1 if substring is not found. |
| `s.startswith(substring)` | Returns True if the string s begins with substring and False otherwise. |