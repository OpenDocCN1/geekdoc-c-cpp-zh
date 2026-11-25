Reason: Header files should contain interface declarations – not implementation details. However, constants are often seen as part of the interface, some very simple functions need to be inline (and therefore in headers) for performance, and current template implementations require complete template definitions in headers.

# Naming and layout

+   R300: Indentations shall be used and be consistent within the same source file.

Reason: Readability and style.

+   R301: Each new statement starts on a new line.

Reason: Readability.

Example:

```
int a = 7; x = a+7; f(x,9); // violation
int a = 7; // OK
x = a+7; // OK
f(x,9); // OK
```

Example:

```
if (p<q) cout << *p; // violation
```

Example:

```
if (p<q)
    cout << *p; // OK
```

+   R302: Identifiers should be given descriptive names.
+   Identifiers may contain common abbreviations and acronyms.
+   When used conventionally, x, y, i, j, etc. are descriptive.
+   Use the number_of_elements style rather than the numberOfElements style.
+   Hungarian notation shall not be used.
+   Type, template, and namespace names (only) start with a capital letter.
+   Avoid excessively long names.

Example: Device_driver and Buffer_pool.

Reason: Readability.

Note: Identifiers starting with an underscore are reserved to the language implementation by the C++ standard and thus banned.

Exception: When calling an approved library, the names from that library may be used.