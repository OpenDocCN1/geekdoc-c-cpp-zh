
## RegExp Instance Methods

The primary method of a RegExp object is exec(), which is intended for use with capturing groups. This method accepts a single argument, which is the string on which to apply the pattern, and returns an array of information about the first match or null if no match was found. The returned array, though an instance of Array, contains two additional properties: index, which is the location in the string where the pattern was matched, and input, which is the string that the expression was run against. In the array, the first item is the string that matches the entire pattern. Any additional items represent captured groups inside the expression (if there are no capturing groups in the pattern, then the array has only one item). Consider the following:

```
var text = "mom and dad and baby";
var pattern = /mom (and dad) (and baby)?/gi;

var matches = pattern.exec(text);
alert(matches.index);    // 0
alert(matches.input);    // "mom and dad and baby"
alert(matches[0]);       // "mom and dad and baby"
alert(matches[1]);       // "and dad and baby"
alert(matches[2]);       // "and baby"
```

RegExpExecExample01.htm

In this example, the pattern has two capturing groups. The innermost one matches " and baby", and its enclosing group matches " and dad" or " and dad and baby". When exec() is called on the string, a match is found. Because the entire string matches the pattern, the index property on the matches array is set to 0. The first item in the array is the entire matched string, the second contains the contents of the first capturing group, and the third contains the contents of the third capturing group.

The exec() method returns information about one match at a time even if the pattern is global. When the global flag is not specified, calling exec() on the same string multiple times will always return information about the first match. With the g flag set on the pattern, each call to exec() moves further into the string looking for matches, as in this example:

```
var text = "cat, bat, sat, fat";
var pattern1 = /.at/;

var matches = pattern1.exec(text);
alert(matches.index);    // 0
alert(matches[0]);       // "cat"
alert(pattern1.lastIndex); // 0

matches = pattern1.exec(text);
alert(matches.index);    // 0
alert(matches[0]);       // "cat"
alert(pattern1.lastIndex); // 0

var pattern2 = /.at/g;
var matches = pattern2.exec(text);
alert(matches.index); // 0
alert(matches[0]); // cat
alert(pattern2.lastIndex); // 0

matches = pattern2.exec(text);
alert(matches.index); // 5
alert(matches[0]); // bat
alert(pattern2.lastIndex); // 8
```

The first pattern in this example, pattern1, is not global, so each call to exec() returns the first match only ("cat"). The second pattern, pattern2, is global, so each call to exec() returns the next match in the string until the end of the string is reached. Note also how the pattern's lastIndex property is affected. In global matching mode, lastIndex is incremented after each call to exec(), but it remains unchanged in nonglobal mode.

> A deviation in the Internet Explorer implementation of JavaScript causes lastIndex to always be updated, even in nonglobal mode.

Another method of regular expressions is test(), which accepts a string argument and returns true if the pattern matches the argument and false if it does not. This method is useful when you want to know if a pattern is matched, but you have no need for the actual matched text. The test() method is often used in if statements, such as the following:

```
var text = "000-00-0000";
var pattern = /\d(3)-\d(2)-\d(4)/;
if (pattern.test(text)){
    alert("The pattern was matched.");
}
```

In this example, the regular expression tests for a specific numeric sequence. If the input text matches the pattern, then a message is displayed. This functionality is often used for validating user input, when you care only if the input is valid, not necessarily why it's invalid.

The inherited methods of toLocaleString() and toString() each return the literal representation of the regular expression, regardless of how it was created. Consider this example:

```
var pattern = new RegExp("\\bc\\at", "gi");
alert(pattern.toString()); // /\bc\at/gi
alert(pattern.toLocaleString()); // /\bc\at/gi
```

Even though the pattern in this example is created using the `RegExp` constructor, the `toLocaleString()` and `toString()` methods return the pattern as if it were specified in literal format.

> The valueOf() method for a regular expression returns the regular expression itself.

## RegExp Constructor Properties

The RegExp constructor function has several properties. (These would be considered static properties in other languages.) These properties apply to all regular expressions that are in scope, and they change based on the last regular-expression operation that was performed. Another unique element of these properties is that they can be accessed in two different ways. Each property has a verbose property name and a shorthand name (except in Opera, which doesn't support the short names). The RegExp constructor properties are listed in the following table.

| VERBOSE NAME | SHORT NAME | DESCRIPTION |
| :--- | :--- | :--- |
| input | $_ | The last string matched against. This is not implemented in Opera. |
| lastMatch | $& | The last matched text. This is not implemented in Opera. |
| lastParen | $+ | The last matched capturing group. This is not implemented in Opera. |
| leftContext | $` | The text that appears in the input string prior to lastMatch. |
| multiline | $* | A Boolean value specifying whether all expressions should use multiline mode. This is not implemented in IE or Opera. |
| rightContext | $' | The text that appears in the input string after lastMatch. |

These properties can be used to extract specific information about the operation performed by `exec()` or `test()`. Consider this example:

```
var text = "this has been a short summer";
var pattern = /(.)hort.g;

/*
 * Note: Opera doesn't support input, lastMatch, lastParen, or multiline.
 * Internet Explorer doesn't support multiline.
 */
if (pattern.test(text)) {
alert(RegExp.input);       //this has been a short summer
alert(RegExp.leftContext); //this has been a
alert(RegExp.rightContext); // summer
alert(RegExp.lastMatch);   //short
alert(RegExp.lastParen);   //s
alert(RegExp.multiline);   //false
}
```

RegExpConstructorPropertiesExample01.htm

This code creates a pattern that searches for any character followed by “hort*” and puts a capturing group around the first letter. The various properties are used as follows:

- The input property contains the original string.
- The leftContext property contains the characters of the string before the word “short”, and the rightContext property contains the characters after the word “short”.
- The lastMatch property contains the last string that matches the entire regular expression, which is “short”.
- The lastParen property contains the last matched capturing group, which is “s” in this case.

These verbose property names can be replaced with the short property names, although you must use bracket notation to access them, as shown in the following example, because most are illegal identifiers in ECMAScript:

![](img/aa3758c8bb399783ef1ddf650540c2c3_176_0.png)

```
var text = "this has been a short summer";
var pattern = /(.)hort.g;

/*
 * Note: Opera doesn't support short property names.
 * Internet Explorer doesn't support multiline.
 */

if (pattern.test(text)){
    alert(RegExp.$_);       //this has been a short summer
    alert(RegExp["$`"]);    //this has been a
    alert(RegExp["$'"]);    // summer
    alert(RegExp["$&"]);    //short
    alert(RegExp["$+"]);    //s
    alert(RegExp["$*"]);   //false
}
```

RegExpConstructorPropertiesExample02.htm

There are also constructor properties that store up to nine capturing-group matches. These properties are accessed via RegExp.$1, which contains the first capturing-group match through
