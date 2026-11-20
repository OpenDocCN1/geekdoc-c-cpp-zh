Despite the similar syntax, JavaScript switch statements behave differently than in other languages: any type of value may be used in a switch statement, and any expression can be used as a valid case. Other languages require the use of primitive values and constants, respectively.

# Indentation

Indentation of the switch statement is a matter of debate among JavaScript developers. Many use the Java style of formatting switch statements, which looks like this:

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    case "third":
        // code
        break;
    default:
        // code
}
```

The unique parts of this format are:

+   - Each case statement is indented one level from the switch keyword.
+   - There is an extra line before and after each case statement from the second one on.

The format of switch statements is rarely included in style guides when this style is used, primarily because it is the format that many editors use automatically.

Although this is the format that I prefer, both Crockford's Code Conventions and the Dojo Style Guide recommend a slightly different format:

```
switch(condition) {
    case "first":
        // code
        break;
    case "second":
        // code
        break;
    case "third":
        // code
        break;
    default:
        // code
}
```