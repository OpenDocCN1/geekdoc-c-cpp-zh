```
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

+   > The input property contains the original string.
+   > The leftContext property contains the characters of the string before the word “short”, and the rightContext property contains the characters after the word “short”.
+   > The lastMatch property contains the last string that matches the entire regular expression, which is “short”.
+   > The lastParen property contains the last matched capturing group, which is “s” in this case.

These verbose property names can be replaced with the short property names, although you must use bracket notation to access them, as shown in the following example, because most are illegal identifiers in ECMAScript:

![](bbox=[0.1, 0.52, 0.16, 0.58])

```
var text = "this has been a short summer";
var pattern = /(.)hort.g;

/*
 * Note: Opera doesn't support short property names.
 * Internet Explorer doesn't support multiline.
 */

if (pattern.test(text)){
    alert(RegExp.$_);       //this has been a short summer
    alert(RegExp["$&"]);    //this has been a
    alert(RegExp["$'"]);    // summer
    alert(RegExp["$+"]);    //short
    alert(RegExp["$*"]);    //s
    alert(RegExp["$**"]);   //false
}
```

RegExpConstructorPropertiesExample02.htm

There are also constructor properties that store up to nine capturing-group matches. These properties are accessed via RegExp.$1, which contains the first capturing-group match through