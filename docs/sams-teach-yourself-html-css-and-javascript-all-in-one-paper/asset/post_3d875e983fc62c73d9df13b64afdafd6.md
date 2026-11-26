
## LISTING 9.1 Continued

```
<style type="text/css">
div {
width:250px;
height:100px;
border:5px solid #000000;
color:black;
font-weight:bold;
text-align:center;
}
div#d1 {
background-color:red;
margin:15px;
}
div#d2 {
background-color:green;
margin:15px;
}
div#d3 {
background-color:blue;
}
div#d4 {
background-color:yellow;
margin:15px;
}
</style>
</head>
<body>
<div id="d1">DIV #1</div>
<div id="d2">DIV #2</div>
<div id="d3">DIV #3</div>
<div id="d4">DIV #4</div>
</body>
</html>
```

You can see the output of Listing 9.1 in Figure 9.2.

Next, working with just the margin property in the style sheet entries in Listing 9.1, let's shift the margins around. In this example, you can't really see the right-side margin on any of these <div> elements because there's nothing to the right of them and they are not aligned to the right. With that in mind, let's set margin-right to 0px in all of these. Beyond that, the next set of goals is to produce the following:

- No margin around the first color block.
- A left-side margin of 15 pixels, a top margin of 5 pixels, and no bottom margin around the second color block.
- A left-side margin of 75 pixels and no top margin or bottom margins around the third color block.
- A left-side margin of 250 pixels and a top margin of 25 pixels around the fourth color block.

![](img/3870a92c21cd6c467f898ec70773caaf_203_0.png)

FIGURE 9.2
The basic color blocks sample page shows four color blocks, each with equal margins.

This seems like it would be straightforward—no margin is being set around the first block. Except we want a margin at the top of the second block, so really there will be a visible margin between the first and second blocks, even if we are not specifying a margin for the first block.

The new style sheet entries for the four named <div>s would now look like this:

```
div#d1 {
background-color:red;
margin:0px;
}
div#d2 {
background-color:green;
margin:5px 0px 0px 15px;
}

div#d3 {
background-color:blue;
margin:0px 0px 0px 75px;
}

div#d4 {
background-color:yellow;
margin:25px 0px 250px;
}
```

The result of the previous code changes (see Figure 9.3) seems random but is actually quite useful for pointing out a few other important points. For example, when you recall that one of the goals was to produce no margin at all around the first color block, you might expect the border of the color block to be flush with the browser window. But, as shown in Figure 9.3, there is a clear space between the content of the page and the frame of the browser window.

![](img/3870a92c21cd6c467f898ec70773caaf_204_0.png)

FIGURE 9.3 Modifications to the color blocks sample page display some different margins.

If we were working on element placement—which we will get to in the next chapter—this would cause a problem in your layout. To ensure that your placements and margins are counted from a position flush with the browser, you will need to address the margin of the <body> element itself. In this case, you would add the following to your style sheet:

```
body {
margin:0px;
}
```

Another "gotcha" to remember is that if you have two bordered elements stacked on top of each other but with no margin between them, the point at which they touch will appear to have a double border. You might then consider making the top element's border-bottom half the height and also make the bottom element's border-top half the width. If you do this, the borders will appear to be the same width as the outer sides when stacked on top of each other.

Also, you might have thought that by using a left-side margin of 250 pixels—the width of the <div>s—the fourth color block would begin where the third color block ended. That is not the case, however, because the third color block has a margin-left of 75 pixels. In order for them to even be close to lining up, the margin-left value for the fourth div would have to be 325 pixels.

Changing the styles to those shown in the code that follows produces the spacing shown in Figure 9.4.

```
body {
margin:0px;
}

div {
width:250px;
height:100px;
color:black;
font-weight:bold;
text-align:center;
}

div#d1 {
background-color: #000000;
background-color:red;
margin:0px;
}

div#d2 {
border-width:6px 6px 3px 6px;
border-style:solid;
border-color:#000000;
background-color:green;
margin:10px 0px 1px 5px;
}
div#d3 {
	border-width:3px 6px 6px 6px;
	border-style:solid;
	border-color:#000000;
	background-color:blue;
	margin:0px 0px 0px 15px;
}
div#d4 {
	border:5px solid #000000;
	background-color:yellow;
	margin:0px 0px 0px 265px;
}
```

These changes give the <body> element a zero margin, thus ensuring that a margin-left value of 25 pixels truly is 25 pixels from the edge of the browser frame. It also shows the second and third color blocks stacked on top of each other, but with modifications to the border element so that a double border does not appear. Additionally, the fourth color block begins where the third color block ends.

FIGURE 9.4 A third modification to the color blocks pulls items into closer relation with each other.

![](img/3870a92c21cd6c467f898ec70773caaf_206_0.png)

As you can see in Figure 9.4, there is some overlap between the right edge of the third color block and the left edge of the fourth color block. Why is that the case, if the color blocks are 250 pixels wide, the third color block has a margin-left value of 15 pixels, and the fourth color block is supposed to have a 265 pixel margin to its left? Well, it does have that 265 pixel margin, but that margin size is not enough because we also have to factor in the 6 pixels of border. If we change the margin property for the fourth color block to reflect the following code, the third and fourth blocks line up according to plan (see Figure 9.5):

```
margin:0px 0px 0px 276px;
```

![](img/3870a92c21cd6c467f898ec70773caaf_207_0.png)

FIGURE 9.5 Changing the margin to allow for 11 pixels of border width.

As shown in these examples, margin specifications are incredibly useful for element placement, but you must use caution when setting these specifications.

## Padding Elements

Padding is similar to margins in that it adds extra space to elements, but the big difference is where that space is located. If you recall, margins are added to the outside of elements. On the other hand, padding adds space inside the rectangular area of an element. As an example, if you create a style rule for an element that establishes a width of 50 pixels and a height of 30 pixels, and then sets the padding of the rule to 5 pixels, the remaining content area will be 40 pixels by 20 pixels. Also, because the padding of an element appears within the element's content area, it will assume the same style as the content of the element, including the background color.

You specify the padding of a style rule using one of the padding properties, which work very much like the `margin` properties. The following padding properties are available for use in setting the padding of style rules:

- `padding-top`—Sets the top padding
- `padding-right`—Sets the right padding
- `padding-bottom`—Sets the bottom padding
- `padding-left`—Sets the left padding
- `padding`—Sets the top, right, bottom, and left padding as a single property

As with margins, you can set the padding of style rules using individual padding properties or the single `padding` property. Padding can also be expressed using either a unit of measurement or a percentage.

Following is an example of how you might set the left and right padding for a style rule so that there are 10 pixels of padding on each side of an element's content:

```
padding-left:10px;
padding-right:10px;
```

As with margins, you can set all the padding for an element with a single property (the `padding` property). To set the padding property, you can use the same three approaches available for the `margin` property. Following is an example of how you would set the vertical padding (top/bottom) to 12 pixels and the horizontal padding (left/right) to 8 pixels for a style rule:

```
padding:12px 8px;
```

Following is more explicit code that performs the same task by specifying all the padding values:

```
padding:12px 8px 12px 8px;
```

In all the previous figures, you'll note that the text DIV #1, DIV #2, and so on appears at the top of the colored block, with just a little space between the border and the text. That amount of space hasn't been specified by any padding value, but it appears as a sort of default within the element. But if you want specific control over your element padding, Listing 9.2 shows some examples. All of the color blocks are 250 pixels wide, 100 pixels high, have a 5-pixel solid black border, and 25 pixels of margin (see Figure 9.6). The fun stuff happens within the padding values for each individual `<div>`.
