![](bbox=[0.35, 0.09, 0.65, 0.23])

FIGURE 3.35 An overlay of one box on top of another.

There may be times when you want several boxes to overlie one another, at least partially, but you want to be certain that they overlie in a certain order. For example, you may want one box to be drawn first, then a second box to be drawn as an overlay over top of the first box, possibly obscuring some or all of the first box. Figure 3.35 illustrates this: a box containing text is drawn first, and then an empty box (basically just a border) is drawn over top of the text box.

The z-index property can be used to define a drawing order for positioned boxes. In its simplest form, the root element of each positioned box is assigned an integer z-index value (this assumes that normal flow is followed for all of the descendants with a positioned box). If this is done, then drawing will proceed as follows. First, the box with the most negative z-index value (if any) will be drawn. Other boxes with negative z-index values will then be drawn on top of this box, proceeding in ascending order, until the box with the negative value closest to 0 has been drawn. At this point, all of the elements that are not positioned are drawn. Finally, all elements with positive z-index values are drawn, again in ascending order. The full definition of z-index, including how ties are broken between elements with the same z-index value (or no value at all) is contained in Section 9.9.1 of the CSS2 specification. But for most purposes, the simple use of z-index described should be sufficient to guarantee the drawing order you want.

To produce the effect shown in Figure 3.35, I used the following style rules:

```
#text { position:absolute; top:10px; left:10px;
font-family:"Courier",monospace; letter-spacing:0.1ex;
background-color:yellow;
z-index:1 }
#overlay { position:absolute; top:10px; left:10px;
width:1.lex; height:4.5em;
border:solid red 1px;
z-index:2 }
```

The first rule is applied to a div containing the text, and the second to an empty div. The key item to notice is that the z-index value of the second div is greater than that of the first, so the second div is drawn on top of the first.

We discussed the display property earlier, but has a keyword value that we did not cover. Specifying none for the value of display tells the browser to, for display purposes, treat the element and all of its descendants as if they did not exist. In other words, the