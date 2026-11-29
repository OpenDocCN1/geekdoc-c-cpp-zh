# 4.1.1 Page Sections (div et al)

| Element | div |
| Description | Section of a page (block) |
| Syntax | `<div>`<br>`content`<br>`</div>` |

HTML has two elements that are very useful for layout. One of these is `div`, a block element that represents a major division or section of a page. The other is `span`, an inline element that represents a meaningful span of text. These elements don't have as much specific meaning as an element like `ul` or `a`; they exist mainly to serve as targets of CSS rules. You can apply a style to a region of your page by wrapping it in a `span` (if it is a short inline part of the page) or a `div` (if it is a large section encompassing one or more block elements), and then applying CSS styles to that `span` or `div`.

The `div` element is a block element that represents a division or section of a page. When we write our ultimate frisbee page, we can wrap each major section's group of paragraphs, headings, and other content in a `div`. By default, a `div` has no onscreen appearance, but if we give it a `class` or `id`, we can apply CSS styles to it and its contents as a group. Even if we don't want to apply any styles to the section of the page, using a `div` is still a good idea because conceptually it adds a bit of semantic information about the organization of the page contents. Example 4.1 demonstrates a `div`.

```
```html
<div id="main">
<h1>Marty's Ultimate Page</h1>
<p>blah blah blah... welcome to my ultimate page!</p>

<h2>Annual Members Meeting</h2>
<p>
The Annual Members Meeting of the Ultimate Players Association
will take place on Sunday, January 20, ...
</p>
</div>

#main {
  background-color: #ddffdd;
  font: 12pt "Tahoma", "Arial", sans-serif;
}
```
```

![](bbox=[0.05, 0.72, 0.45, 0.87])

Example 4.1 Page sections with div