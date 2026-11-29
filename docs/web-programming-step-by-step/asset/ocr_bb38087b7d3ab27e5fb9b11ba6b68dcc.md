# 15.3.6 Regular Expressions in JavaScript

Like PHP, JavaScript has built-in support for regular expressions. In a sense, JavaScript's is even better than PHP's in that regular expressions are actually a built-in data type in JavaScript. Unlike in PHP where the function accepts the regex and the string to process as parameters, JavaScript uses a more object-oriented approach were various objects contain methods that expect regular expressions to be passed.

With the new HTML5 form validation regex features, regular expressions in JavaScript are no longer needed for most form validation. But they are still a useful part of the language and can be used to perform more complex checking logic than is possible with the HTML5 pattern attributes. Also, the new HTML5 features aren't universally supported in all browsers, while JavaScript's regex functionality is a core part of the language that is well supported even in older browsers.

The most basic way to use regular expressions in JavaScript is to call methods of string objects that accept regular expressions as parameters. Table 15.6 lists these methods. For example, the match method accepts a regex as a parameter and returns whether the string fits the pattern described by the regex. Technically, the method returns the matches themselves as an array of strings, or null if there are no such matches. You don't need to look at the array, though, if you just want to see whether the string fits the pattern or not. You can just check whether the result of the function is "truthy" by using the function call itself as the test within an if statement:

```
if (string.match(/pattern/)) {
    statements;
}
```

| Method | Description |
| :--- | :--- |
| string.match(regex) | returns an array containing pattern(s) where the given regex pattern is found in the given string, or null if no match found |
| string.replace(regex, replacement) | returns a new string with some/all occurrences of the given regex replaced by the given text |

Table 15.6 JavaScript string regular expression methods

JavaScript regular expressions have one important difference from PHP's in that they replace only a single occurrence of the pattern by default. If you want to replace the pattern globally in the string, you must place a g flag after the closing / of the regular expression. Example 15.18 demonstrates the use of some string methods to perform manipulations on the text in a text box on a page.

```
// suppose that the user has typed "Marty Stepp" into the "name" text box
var str = document.getElementById("username").value;
if (str.match(/Marty/)) {
    str = str.replace(/[a-z]/, "x"); // "Mxrty Stepp"
    str = str.replace(/[a-z]/g, "x"); // "Mxxx x Sxxx"
    str = str.replace(/[^A-Z]+/g, ""); // "MS"
}
...
```

Example 15.18 Using JavaScript regular expression string methods

You can store a regular expression in a variable and manipulate it as you would any other object, demonstrated in Example 15.19.