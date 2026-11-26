The contents of this page are set up in two <div> elements that sit next to each other: one is given an id value of nav and the other is given an id value of content. The only styles assigned to anything in this basic page are the width, margin, and float values associated with each <div>. No styles have been applied to the list elements.

To differentiate between the links in the list in the content area and the links present in the list in the side navigation, add the following styles to the style sheet:

```
#nav a {
 text-decoration: none;
}
#content a {
 text-decoration: none;
 font-weight: bold;
}
```

These styles simply say that all <a> links in the <div> with the id of nav have no underline, and all <a> links in the <div> with the id of content have no underline and are bold. The difference is shown in Figure 11.8.

FIGURE 11.8 Differentiating the list elements using CSS.

![](bbox=[0.31, 0.51, 0.84, 0.78])

But to really make the side navigation list look like something special, you have to dig deeper into the style sheet.