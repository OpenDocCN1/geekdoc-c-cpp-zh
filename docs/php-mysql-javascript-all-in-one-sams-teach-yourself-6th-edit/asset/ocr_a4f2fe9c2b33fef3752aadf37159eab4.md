```
<style type="text/css">
footer {
    font-size: 9pt;
    line-height: 12pt;
    text-align: center;
}
</style>
</head>
<body>
...
<footer>
Copyright 2017 Acme Products, Inc.
</footer>
</body>
</html>
```

In the listing code, the footer style class is specified in an internal style sheet that appears in
the head of the page. The style class is now available for use within the body of this page, and
only within this page. In fact, it is used in the body to style the copyright notice.

Internal style sheets are handy if you want to create a style rule that is used multiple times
within a single page. However, in some instances, you might need to apply a unique style to
one particular element. This calls for an inline style rule, which enables you to specify a style
for only a small part of a page, such as an individual element. For example, you can create and
apply a style rule within a <p>, <div>, or <span> tag via the style attribute. This type of style
is known as an inline style because it is specified right there in the middle of the HTML code.

# NOTE

The <span> and </span> tags are dummy tags that do nothing in and of themselves except specify
a range of content to apply any style attributes that you add. The only difference between <div>
and <span> is that <div> is a block element and, therefore, forces a line break, whereas <span> is
an inline element and doesn't force a break. Therefore, you should use <span> to modify the style
of any portion of text that is to appear in the middle of a sentence or paragraph without any line
break.

Here's how a sample style attribute might look:

```
<p style="color:green">
This text is green, but <span style="color:red">this text is
red.</span>
Back to green again, but...
</p>
<p>
...now the green is over, and we're back to the default color
for this page.
</p>
```