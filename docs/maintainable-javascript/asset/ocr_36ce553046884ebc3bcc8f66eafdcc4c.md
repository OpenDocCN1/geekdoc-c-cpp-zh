Variables should not be declared in the initialization section of a `for` statement.

```
```
// Good
var i,
    len;

for (i=0, len=10; i < len; i++) {
  // code
}
```
```

```
```
// Bad: Variables declared during initialization
for (var i=0, len=10; i < len; i++) {
  // code
}
```
```

```
```
// Bad: Variables declared during initialization
for (var prop in object) {
  // code
}
```
```

When using a `for-in` statement, double-check if you need to use `hasOwnProperty()` to filter out object members.

# ## while Statement

The `while` class of statements should have the following form:

```
```
while (condition) {
  statements
}
```
```

# ## do Statement

The `do` class of statements should have the following form:

```
```
do {
  statements
} while (condition);
```
```

Note the use of a semicolon as the final part of this statement. There should be a space before and after the `while` keyword.

# ## switch Statement

The `switch` class of statements should have the following form:

```
```
switch (expression) {
  case expression:
    statements

  default:
    statements
}
```
```