> When in standards mode, all measurements have to include a unit of measure. In quirks mode, you can set style.width to be "20" and it will assume that you mean "20px"; in standards mode, setting width to "20" will be ignored because it has no unit of measure. In practice, it's best to always include the unit of measurement.

Styles specified in the style attribute can also be retrieved using the style object. Consider the following HTML:

```
<div id="myDiv" style="background-color: blue; width: 10px; height: 25px"></div>
```

The information from this element's style attribute can be retrieved via the following code:

```
alert(myDiv.style.backgroundColor); //"blue"
alert(myDiv.style.width); //"10px"
alert(myDiv.style.height); //"25px"
```

If no style attribute is specified on an element, the style object may contain some default values but cannot give any accurate information about the styling of the element.

# DOM Style Properties and Methods

The DOM Level 2 Style specification also defines several properties and methods on the style object. These properties and methods provide information about the contents of the element's style attribute and enabling changes. They are as follows:

+   cssText — As described previously, provides access to the CSS code of the style attribute.

+   length — The number of CSS properties applied to the element.

+   parentRule — The CSSRule object representing the CSS information. The CSSRule type is discussed in a later section.

+   getPropertyCSSValue(propertyName) — Returns a CSSValue object containing the value of the given property.

+   getPropertyPriority(propertyName) — Returns "important" if the given property is set using !important; otherwise it returns an empty string.

+   getPropertyValue(propertyName) — Returns the string value of the given property.

+   item(index) — Returns the name of the CSS property at the given position.

+   removeProperty(propertyName) — Removes the given property from the style.

+   setProperty(propertyName, value, priority) — Sets the given property to the given value with a priority (either "important" or an empty string).

The cssText property allows access to the CSS code of the style. When used in read mode, cssText returns the browser's internal representation of the CSS code in the style attribute. When used