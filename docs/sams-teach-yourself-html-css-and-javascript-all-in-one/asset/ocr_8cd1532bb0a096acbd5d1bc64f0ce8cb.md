```
<ul>
<li><a href="#Mission">Mission</a></li>
<li><a href="#History">History</a></li>
<li><a href="#Executive Team">Executive Team</a></li>
<ul>
<li><a href="#raquo; CEO</a></li>
<li><a href="#raquo; CFO</a></li>
<li><a href="#raquo; COO</a></li>
<li><a href="#raquo; Other Minions</a></li>
</ul>
</li>
<li><a href="#Contact Us">Contact Us</a></li>
</ul>
```

![](bbox=[0.11, 0.34, 0.63, 0.62])

FIGURE 11.10 The list items now change color when the mouse hovers over them.

This code produces a nested list under the Executive Team link (see Figure 11.11). The &raquo; HTML entity produces the right-pointing arrows that are displayed before the text in the new links.

The new items appear as block elements within the list, but the hierarchy of information is not visually represented. To add some sort of visual element that identifies these items as sub-navigational elements attached to the Executive Team link, modify the style sheet again to add some indentation.

But before doing that, modify some of the other style sheet entries as well. In the previous section, we added selectors such as #nav ul and #nav li, which indicate “all <ul> in the <div> called nav” and “all <li> in the <div> called nav,” respectively. However, we now have two instances of <ul> and another set of <li> elements with the <div> called nav, all of which we want to appear different from the original set.