loaded into the browser the link will be yellow. A fine point is that the current CSS 2.1 draft recommendation [W3C-CSS-2.1] allows a browser to ignore a pseudo-class style rule that would change the positioning of any elements within the browser. Color changes are therefore good choices as declarations for a rule that uses a pseudo-class selector, while even a seemingly innocuous declaration involving boldfacing should be used with caution (since boldfacing can increase the width of text and therefore move other elements).

Finally, a selector may be specialized so that it holds only within the content of certain element types. For example, the rule

```
ul span { font-variant:small-caps }
```

says that the text within a span element that is in turn part of the content of an unordered, or bulleted, list (ul element) should be displayed using a small-cap font. Such a selector is known as a descendant selector. Notice that only the span within the bulleted list item in Figure 3.8 is displayed in the small-cap format.

Class selectors can also be included in the ancestor list; for example, the selector

```
.special span
```

would apply to any span element within the content of any element belonging to the class special. More generally, a white-space-separated list of element and/or class names may be used as a selector, representing a chain of elements each of which must be a descendant of the element to its left in order for the selector to apply. For example, the rule

```
ul ol li { letter-spacing:1em }
```

applies only to an li element within an ol (ordered, or numbered, list) element that is within a ul element. Thus, the numbered item in the second paragraph displays in the letterspaced format, because this paragraph's numbered list is contained within a bulleted list, but the numbered list in the third paragraph does not use this format, because it is not contained within a bulleted list.

# 3.3.2 At-Rules

So far, we have covered the ruleset form of style rules. The other form of rule is called an at-rule. The only at-rule that is widely supported and used at the time of this writing is the rule beginning with @import. This rule is used to input one style sheet file into another one. For example, a style sheet such as

```
@import url("general-rules.css"); h1, h2 { background-color: aqua }
```

will first read in rules from the file general-rules.css before continuing with the other rule in this style sheet. The url() function is used to mark its string argument as a URL. Single quotes can be used for this argument rather than double quotes; in fact, the quotes are not required at all. The URL can be absolute or relative. If it is a relative URL, like the one