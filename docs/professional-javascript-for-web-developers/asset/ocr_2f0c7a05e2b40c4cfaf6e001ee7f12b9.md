Each of these properties can be used both to retrieve the corresponding attribute value and to change the value. Consider the following HTML element:

```
<div id="myDiv" class="bd" title="Body text" lang="en" dir="ltr"></div>
```

![](bbox=[0.04, 0.16, 0.12, 0.21])

HTMLElementsExample01.htm

All of the information specified by this element may be retrieved using the following JavaScript code:

```
var div = document.getElementById("myDiv");
alert(div.id); // "myDiv"
alert(div.className); // "bd"
alert(div.title); // "Body text"
alert(div.lang); // "en"
alert(div.dir); // "ltr"
```

It's also possible to use the following code to change each of the attributes by assigning new values to the properties:

```
div.id = "someOtherId";
div.className = "ft";
div.title = "Some other text";
div.lang = "fr";
div.dir = "rtl";
```

HTMLElementsExample01.htm

Not all of the properties effect changes on the page when overwritten. Changes to id or lang will be transparent to the user (assuming no CSS styles are based on these values), whereas changes to title will be apparent when the mouse is moved over the element. Changes to dir will cause the text on the page to be aligned to either the left or the right as soon as the property is written. Changes to className may appear immediately if the class has different CSS style information than the previous one.

As mentioned previously, all HTML elements are represented by an instance of `HTML.Element` or a more specific subtype. The following table lists each HTML element and its associated type (italicized elements are deprecated). Note that these types are accessible in Opera, Safari, Chrome, and Firefox via JavaScript but not in Internet Explorer prior to version 8.

| ELEMENT | TYPE | ELEMENT | TYPE |
|---|---|---|---|
| A | HTMLAnchorElement | INPUT | HTMLInputElement |
| ABBR | HTMLElement | INS | HTMLModElement |
| ACRONYM | HTMLElement | ISINDEX | HTMLIsIndexElement |
| ADDRESS | HTMLElement | KBD | HTMLElement |