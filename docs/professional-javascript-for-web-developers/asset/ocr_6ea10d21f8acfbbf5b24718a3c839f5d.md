The important thing to remember about computed styles in all browsers is that they are read-only; you cannot change CSS properties on a computed style object. Also, the computed style contains styling information that is part of the browser’s internal style sheet, so any CSS property that has a default value will be represented in the computed style. For instance, the `visibility` property always has a default value in all browsers, but this value differs per implementation. Some browsers set the `visibility` property to “visible” by default, whereas others have it as “inherit”. You cannot depend on the default value of a CSS property to be the same across browsers. If you need elements to have a specific default value, you should manually specify it in a style sheet.

# Working with Style Sheets

The `CSSStyleSheet` type represents a CSS style sheet as included using a `<link>` element or defined in a `<style>` element. Note that the elements themselves are represented by the `HTMLLinkElement` and `HTMLStyleElement` types, respectively. The `CSSStyleSheet` type is generic enough to represent a style sheet no matter how it is defined in HTML. Furthermore, the element-specific types allow for modification of HTML attributes, whereas a `CSSStyleSheet` object is, with the exception of one property, a read-only interface. You can determine if the browser supports the DOM Level 2 style sheets using the following code:

```
var supportsDOM2StyleSheets = document.implementation.hasFeature('StyleSheets', '2.0');
```

The `CSSStyleSheet` type inherits from `StyleSheet`, which can be used as a base to define non-CSS style sheets. The following properties are inherited from `StyleSheet`:

+   disabled — A Boolean value indicating if the style sheet is disabled. This property is read/write, so setting its value to `true` will disable a style sheet.

+   href — The URL of the style sheet if it is included using `<link>`; otherwise, this is `null`.

+   media — A collection of media types supported by this style sheet. The collection has a `length` property and `item()` method, as with all DOM collections. Like other DOM collections, you can use bracket notation to access specific items in the collection. An empty list indicates that the style sheet should be used for all media. In Internet Explorer 8 and earlier, `media` is a string reflecting the media attribute of the `<link>` or `<style>` element.

+   ownerNode — Pointer to the node that owns the style sheet, which is either a `<link>` or a `<style>` element in HTML (it can be a processing instruction in XML). This property is `null` if a style sheet is included in another style sheet using `@import`. Internet Explorer 8 and earlier do not support this property.

+   parentStyleSheet — When a style sheet is included via `@import`, this is a pointer to the style sheet that imported it.

+   title — The value of the `title` attribute on the `ownerNode`.

+   type — A string indicating the type of style sheet. For CSS style sheets, this is “text/css”.