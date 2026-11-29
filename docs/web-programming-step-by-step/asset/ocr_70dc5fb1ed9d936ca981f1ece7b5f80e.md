has scrolled down. The menubar section of the page remains in its original place and does not scroll with the other page contents underneath it.

```
```html
<div id="area1">...</div>
<div id="area2">
<div id="menubar">...</div>
</div>
<p>...</p>
```
```

```
```css
#menubar {
position: fixed;
top: 20px;
right: 40px;
width: 100px;
}
```
```

# Example 4.39 Fixed positioning

![](bbox=[0.3, 0.34, 0.72, 0.58])

# Figure 4.15 Fixed positioning (output, after scrolling down the page)

The left, right, top, or bottom value can be negative to cause an element to sit outside the visible browser window. This can create a nice “hanging” effect of an element that’s partially off the page. Example 4.40 shows the necessary CSS and Figure 4.16 shows a diagram of the resulting appearance.

```
```css
#menubar {
position: fixed;
top: 20px;
left: -50px;
width: 100px;
}
```
```

# Example 4.40 Fixed position with negative offset