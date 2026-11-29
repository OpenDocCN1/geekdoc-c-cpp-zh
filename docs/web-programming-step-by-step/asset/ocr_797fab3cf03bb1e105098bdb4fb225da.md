```
var regex = /[A-Z]+/;
var str = "hello there";
if (str.match(regex)) {
    alert("Non-letter detected!");
}
```

# Example 15.19 Regular expression stored as variable

Regular expressions in JavaScript are actually objects of a type called RegExp. You can create objects of type RegExp in your code using the RegExp constructor, which takes as its parameters a string representing a regular expression pattern and another string representing any flags such as g (global) or i (case-insensitive). The /pattern/ syntax is a shorthand for creating a RegExp object.

```
var name = new RegExp(pattern, modifiers);
```

Normally you don't need to explicitly construct a regular expression RegExp using its constructor; the one case where you might want to do so is if you have a string in your code at runtime that you would like to use as a regular expression. A RegExp object can be passed to the string methods match and replace shown previously, or for matching you can instead call the RegExp's own test or exec methods that accept strings as parameters and return information about whether the string matches the expression. Notice that, as in PHP, when your regex is a string and you want to include a backslash \\ in the regex, you must actually write two backslashes, \\\\.

```
var dollars = "$[0-9]+\\.[0-9]{2}";
var regex = new RegExp(dollars, "g");
if (regex.test("$123.45")) { ... }
```

# Final Thoughts

Client-side validation is easily defeated, but that doesn't mean you shouldn't use it. Most users appreciate it if you notify them that they've provided invalid data before they submit it, because it saves them the hassle of going back and filling out the form again. However, it should not be your only line of defense. In your server-side code, always double-check. Never assume that the data given to you by the user has passed your page's client-side validation checks and patterns, because it's easy for the user to alter the page and violate this assumption. Assume nothing; trust no one.

# Self-Check

+   11. What is the difference between implicit and explicit validation? Give one example of each.
+   12. What is the difference between client-side and server-side validation? Is one better or worse than the other, and if so, why?
+   13. What are two ways that an attacker can get around client-side validation?
+   14. How do regular expressions help aid in the process of performing input validation?
+   15. What regular expressions matches DNA (strings of A, C, G, or T)?
+   16. What regular expression matches letter grades such as A, B+, or D- ?
+   17. What regular expression matches dollar amounts of at least $100.00 ?