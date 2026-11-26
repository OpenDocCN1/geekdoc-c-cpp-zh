Here's how a sample style attribute might look:

```
```html
<p style="color:green">
This text is green, but <span style="color:red">this text is red</span>.
Back to green again, but...
</p>

<p>
...now the green is over, and we're back to the default color
for this page.
</p>
```
```

This code makes use of the <span> tag to show how to apply the color property in an inline style rule. In fact, both the <p> tag and the <span> tag in this example use the color property as an inline style. What's important to understand is that the color:red style property overrides the color:green style property for the text appearing between the <span> and </span> tags. Then in the second paragraph, neither of the color styles applies because it is a completely new paragraph that adheres to the default color of the entire page.

# Validate Your Style Sheets

Just as it is important to validate your HTML or XHTML markup, it is important to validate your style sheet. A specific validation tool for CSS can be found at http://jigsaw.w3.org/css-validator/. Just like the validation tool discussed in Chapter 2, “Understanding HTML and XHTML Connections,” you can point the tool to a web address, upload a file, or paste content into the form field provided. The ultimate goal is a result such as that shown in Figure 3.8: valid!

![](bbox=[0.11, 0.5, 0.57, 0.82])

FIGURE 3.8 The W3C CSS Validator shows there are no errors in the style sheet contents of Listing 3.1.