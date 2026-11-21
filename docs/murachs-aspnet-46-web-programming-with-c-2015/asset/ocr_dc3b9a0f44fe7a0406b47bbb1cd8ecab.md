# Three ways to provide styles

**Use an external style sheet by coding a link element in the head section**
`<link rel="stylesheet" href="Content/site.css">`

**Embed the styles in the head section**
`<style>
body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 87.5%; }
h1 { font-size: 250%; }
</style>`

**Use the style attribute of an element to provide inline styles**
`<span style="color: red; font-size: 14pt;">Warning!</span>`

+   **The sequence in which styles are applied**
+   - Styles from an external style sheet
+   - Embedded styles
+   - Inline styles

# A head element that includes two external style sheets

```
`<head>
<title>The Halloween Store</title>
<link rel="stylesheet" href="site.css">
<link rel="stylesheet" href="order.css">
</head>`
```

+   **The sequence in which styles are applied**
+   - From the first external style sheet to the last

# How to generate a link element for an external style sheet

+   - To generate a link element in Source view, drag the style sheet from the Solution Explorer into the head element for the page.
+   - To generate a link element in Design view, choose the Format➝Attach Style Sheet command and select the style sheet from the Select Style Sheet dialog box.

# Description

+   - It's a best practice to use *external style sheets* because that leads to better separation of concerns. Specifically, you separate the content for a page (HTML) from its formatting (CSS).
+   - External style sheets also make it easy to use the same styles for two or more pages. In contrast, if you use *embedded styles* or *inline styles*, you have to copy the styles to other documents before you can use them again.
+   - If more than one rule for the same property is applied to the same element, the last rule overrides the earlier rules.