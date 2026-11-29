![](bbox=[0.326, 0.096, 0.656, 0.345])

# FIGURE 2.14 Browser rendering the three HTML list types.

```
<ol>
<li>Numbered list item 1</li>
<li>Numbered list item 2</li>
</ol>
<dl>
<dt>Term</dt>
<dd>Definition of term</dd>
<dt>Term 2</dt>
<dd>Definition of term 2</dd>
</dl>
```

As shown, the HTML syntax for all three types of lists is similar. First, the type of list is indicated by using either a ul (unordered list), ol (ordered list), or dl (definition list) start tag (each of the tag names ends in the letter “el,” not the number “one”). All three elements are block elements, so a list by default begins on a new line when displayed in the browser. Each item in an unordered or ordered list is made the content of an li (list item) element. For a definition list, each term is made the content of a dt (definition term) element, and each term description is made the content of a dd element that immediately follows the dt element being described. For all three types of list, the list is terminated by following the last item in the list with the appropriate end tag.

Lists can be nested to produce an outline layout. For example, the markup

```
<ul>
<li>Bulleted list item
    <ul>
    <li>Nested list item 1</li>
    <li>Nested list item 2</li>
    </ul>
</li>
<li>Bulleted list item 2</li>
</ul>
```