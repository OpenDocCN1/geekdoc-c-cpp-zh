JavaScript also has do/while loops, using the same syntax and behavior as C and Java. A do/while loop performs its test at the end of each pass of the loop rather than at the start, so it is guaranteed to execute its body at least once. The syntax is shown in Example 8.42, but we will not cover do/while in detail.

```
do {
 statements;
 while (test);
}
```

# Example 8.42 Syntax template for do/while loop

# Self-Check

+   14. Why does JavaScript have both an == and === operator? What is the difference?

+   15. Are each of the following expressions "truthy" or "falsey"?

+   - o 0.000
+   - o "no"
+   - o null
+   - o ""
+   - o "false"
+   - o parseInt(0.97)
+   - o 42 / "ten"

+   16. What value is stored in each variable in each of the following expressions?

+   - o var a = 2 || 3;
+   - o var b = 0 || 42;
+   - o var c = 0 && 42;
+   - o var d = "you" && "me";
+   - o var e = "ok" && null;
+   - o var f = "" && "0" || "1";
+   - o var g = null || 1 || null || 2;

+   17. Write a better version of the following code with a more concise if test:

```
if (amount == null || amount == undefined) {
 var warning = document.getElementById("warningarea");
 warning.innerHTML = "You did not type an amount! Try again.");
}
```