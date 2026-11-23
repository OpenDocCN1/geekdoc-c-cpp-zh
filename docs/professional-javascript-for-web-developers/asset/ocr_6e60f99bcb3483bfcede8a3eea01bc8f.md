With the exception of disabled, the rest of these properties are read-only. The CSSStyleSheet type supports all of these properties and the following properties and methods:

+   - cssRules — A collection of rules contained in the style sheet. Internet Explorer 8 and earlier don't support this property but have a comparable property called rules. Internet Explorer 9 supports both cssRules and rules.
+   - ownerRule — If the style sheet was included using @import, this is a pointer to the rule representing the import; otherwise, this is null. Internet Explorer does not support this property.
+   - deleteRule(index) — Deletes the rule at the given location in the cssRules collection. Internet Explorer 8 and earlier do not support this method, but it does have a similar method called removeRule(). Internet Explorer 9 supports both deleteRule() and removeRule().
+   - insertRule(rule, index) — Inserts the given string rule at the position specified in the cssRules collection. Internet Explorer 8 and earlier do not support this method but have a similar method called addRule(). Internet Explorer 9 supports both insertRule() and addRule().

The list of style sheets available on the document is represented by the document.styleSheets collection. The number of style sheets on the document can be retrieved using the length property, and each individual style sheet can be accessed using either the item() method or bracket notation. Here is an example:

```
var sheet = null;
for (var i=0, len=document.styleSheets.length; i < len; i++){
    sheet = document.styleSheets[i];
    alert(sheet.href);
}
```

StyleSheetsExample.htm

This code outputs the href property of each style sheet used in the document (<style> elements have no href).

The style sheets returned in document.styleSheets vary from browser to browser. All browsers include <style> elements and <link> elements with rel set to “stylesheet”. Internet Explorer and Opera also include <link> elements where rel is set to “alternate stylesheet”.

It’s also possible to retrieve the CSSStyleSheet object directly from the <link> or <style> element. The DOM specifies a property called sheet that contains the CSSStyleSheet object, which all browsers except Internet Explorer support. Internet Explorer supports a property called styleSheet that does the same thing. To retrieve the style sheet object across browsers, you can use the following code:

```
function getStyleSheet(element){
    return element.sheet || element.styleSheet;
}
//get the style sheet for the first <link/> element
```