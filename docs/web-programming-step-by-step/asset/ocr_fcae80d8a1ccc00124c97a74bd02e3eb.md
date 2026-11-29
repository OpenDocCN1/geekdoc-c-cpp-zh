```
<p>
<img class="hovericon" src="images/boris.png" alt="Boris" />
Boris Sadigov (born July 30, 1972) is a fictional Uzbekestan journalist played by British-Jewish comedian Sasha Von Neumann. He is the main character portrayed in the controversial and successful film Boris: Culinary Learnings of America for Make Money to Glorious Nation of Uzbekistan. Boris ...
</p>
```

```
img.hovericon {
float: right;
width: 138px;
}
```

![](bbox=[0.76, 0.3, 0.91, 0.42])

Boris Sadigov (born July 30, 1972) is a fictional Uzbekestan journalist played by British-Jewish comedian Sasha Von Neumann. He is the main character portrayed in the controversial and successful film Boris: Culinary Learnings of America for Make Money to Glorious Nation of Uzbekistan. Boris

# Example 4.21 Floating Image

If a floating block element has lengthy inline content, it should have a width property value to constrain its width. If no width is specified, the floating element's content will occupy 100% of the page width, and there will be no room for content to wrap around it. Figure 4.9 shows several floating elements, some of which have width settings and some that do not. Notice that the second paragraph, which floats but has no width setting, occupies 100% of the width of the page.

![](bbox=[0.04, 0.58, 0.93, 0.74])

# Figure 4.9 Floating elements with widths

# 4.3.2 The clear Property

| Property | Meaning | Values |
|---|---|---|
| clear | whether to move this element below any prior floating elements in the document | left, right, both, none (default) |

The clear property disallows any floating elements from overlapping some other element. You place this element below any left-floating elements by setting clear to left, or place it below any