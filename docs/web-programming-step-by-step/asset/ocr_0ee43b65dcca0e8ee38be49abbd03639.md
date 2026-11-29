# relative positioning

Setting the location of an element to an offset from its normal static position.

The default position is static, meaning to place the element within the normal document flow. But we can lift the element out of the normal flow in many different ways. Example 4.35 demonstrates *relative positioning*, which lets you shift an element’s position slightly relative to its normal static position.

```
<p>
This example has <span id="lifted">some text</span>
</p>
```

```
#lifted {
position: relative;
left: 0.5em;
top: 1em;
border: 2px solid black;
}
```

This example has [box] with a relative position.

# Example 4.35 Relative positioning

After setting the position to relative on the element, you can set its top, bottom, left, or right properties to specify the relative adjustments to those respective edges of the element’s box.

# Absolute Positioning

# absolute positioning

Setting the location of an element to an offset from the block element containing it.

Elements with a position of *absolute* are given an *absolute position* on the page and are removed from the normal flow. They are positioned on an offset relative to the block element containing them, assuming that block also uses *absolute* or *relative* positioning. (If it doesn’t, the position is relative to the edges of the overall web page.)

Other elements on the page completely ignore the absolutely positioned element when laying themselves out. It’s as though the element isn’t even there, as far as their layout and positioning is concerned. Example 4.36 demonstrates absolute positioning, and Figure 4.13 shows the appearance.

```
<div id="area1">...</div>
<div id="area2">
...
<div id="menubar">...</div>
</div>
<p>...</p>
```

```
#menubar {
position: absolute;
top: 20px;
right: 40px;
width: 100px;
}
```

# Example 4.36 Absolute positioning