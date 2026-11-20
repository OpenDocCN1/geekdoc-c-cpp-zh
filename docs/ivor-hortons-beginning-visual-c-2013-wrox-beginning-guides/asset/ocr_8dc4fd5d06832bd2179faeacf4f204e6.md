| OPERATOR | USAGE |
| :--- | :--- |
| = | Copies one string to another, as in:
str1 = str2;
str1 = _T("A normal string"); |
| + | Concatenates two or more strings, as in:
str1 = str2 + str3 + _T(" more"); |
| += | Appends a string to an existing CString object, as in:
str1 += str2; |
| == | Compares two strings for equality, as in:
if(str1 == str2) /do something... |
| < | Tests if one string is less than another. |
| <= | Tests if one string is less than or equal to another. |
| > | Tests if one string is greater than another. |
| >= | Tests if one string is greater than or equal to another. |

The variables str1 and str2 in the preceding table are CString objects.

CString objects automatically grow as necessary, such as when you add an additional string to the end of an existing object. For example:

```
CString str (_T("A fool and your money"));
str += _T(" are soon partners.");
```

The first statement declares and initializes the object str. The second statement appends an additional string to str, so the length of str automatically increases.

# USING AN EDIT BOX CONTROL

An edit box control is for managing text entry to an application. You will use an edit box control to add annotations to a sketch in Sketcher. You'll need a new Sketcher element type, CText, that encapsulates a text string, and a menu item in the Element menu to set TEXT mode for creating elements. Because a text element needs only one reference point, you can create it in the OnLButtonDown() handler in the view class. You'll add this text capability to Sketcher in the following sequence:

+   1. Create a dialog resource and its associated class with an edit box control for input.
+   2. Add the new menu item.