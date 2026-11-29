A floating element's vertical position is the same as it otherwise would have been on the page. Its horizontal position is flush left or right edge of the document. If the floating element is contained within another block element, it floats against the edge of that element instead. If you want it to float a bit of distance away from the edge, you can set a margin on the floating element. There is no way to float content in the center of the page, only to the left or right edge, which can be frustrating for new web developers.

**floating element**
One that is lifted out of the normal page layout and placed against the far left or right edge of the page or its containing element.

Floating elements are great for elements that you want to “hover” on one edge of your page, with multiple lines of text wrapping around them. Example 4.20 demonstrates a floating element, and Figure 4.8 shows a sketch of the layout that would result in the browser.

```
<div id="sidebar">...</div>
<h1>...</h1>
<p>...</p>
<p>...</p>

#sidebar {
    float: right;
}
```

![](bbox=[0.29, 0.41, 0.72, 0.69])

Many new web programmers don't understand the difference between floating and alignment. They decide that if they want something on the right side of the page, they should always float it right. But floating is a more drastic measure than simple alignment. A floating element is removed from the normal block flow of the document; other block elements lay themselves out around and underneath the floating element, ignoring it for layout purposes. But the inline content within those block elements does respect the floating element and wraps neatly around it. The rule of thumb is, if you simply want something on the left or right side of the page, align it. If you want it to hover on that side of the page with other content wrapping around it, float it.

Normally we float block elements such as a div, and in fact when any element is floated it is thereafter treated as a block box. This means that it can have a width setting and horizontal margins, unlike most inline content. One inline element that is often floated is img, producing a hovering image next to a multi-line section of text. This also avoids the nuisance of placing a tall image inline with a large amount of shorter neighboring text. Example 4.21 demonstrates a floating image.