the following assignment statements are valid:

```
firstName = "Abraham";
middleName = firstName;
middleName = "";
lastName = "Lincoln";
title = "President";
middleInitial = ' ';
letter = middleInitial;
```

However, these assignments are not valid:

| Invalid Assignment Statement | Reason |
| :--- | :--- |
| `middleInitial = "A.";` | `middleInitial is of type char; "A." is of type string.` |
| `letter = firstName;` | `letter is of type char; firstName is of type string.` |
| `firstName = Thomas;` | `Thomas is an undeclared identifier.` |
| `"Edison" = lastName;` | `Only a variable can appear to the left of =.` |
| `lastName = ;` | `The expression to the right of = is missing.` |

# String Expressions

Although we can’t perform arithmetic on strings, the **string** data type provides a special string operation, called **concatenation**, that uses the + operator. The result of concatenating (joining) two strings is a new string containing the characters from both strings. For example, given the statements

```
string bookTitle;
string phrase1;
string phrase2;
```

```
phrase1 = "Programming and ";
phrase2 = "Problem Solving";
```

we could write

```
bookTitle = phrase1 + phrase2;
```

This statement retrieves the value of **phrase1** from memory and concatenates the value of **phrase2** to form a new, temporary string containing the characters

> "Programming and Problem Solving"

This temporary string (which is of type **string**) is then assigned to (stored into)