This style sets the position property to absolute, which is necessary for the style sheet to use absolute positioning. Additionally, the left and top properties are set for each of the inherited <div> style rules. However, the position of each of these rules is set so that the elements are displayed overlapping each other, as Figure 3.5 shows.

Now we're talking layout! Figure 3.5 shows how absolute positioning enables you to place elements exactly where you want them. It also reveals how easy it is to arrange elements so that they overlap. You might be curious about how a web browser knows which elements to draw on top when they overlap. The next section covers how you can control stacking order.

# Controlling the Way Things Stack Up

In certain situations, you want to carefully control the manner in which elements overlap each other on a web page. The z-index style property enables you to set the order of elements with respect to how they stack on top of each other. The name z-index might sound a little strange, but it refers to the notion of a third dimension (Z) that points into the computer screen, in addition to the two dimensions that go across (X) and down (Y) the screen. Another way to think of the z-index is to consider the relative position of a single magazine within a stack of magazines. A magazine nearer to the top of the stack has a higher z-index than a magazine lower in the stack. Similarly, an overlapped element with a higher value for its z-index is displayed on top of an element with a lower value for its z-index.

The z-index property is used to set a numeric value that indicates the relative z-index of a style rule. The number assigned to z-index has meaning only with respect to other style rules in a style sheet, which means that setting the z-index property for a single rule doesn't mean much. On the other hand, if you set z-index for several style rules that apply to overlapped elements, the elements with higher z-index values appear on top of elements with lower z-index values.

> NOTE
> Regardless of the z-index value you set for a style, an element displayed with the rule will always appear on top of its parent.

Listing 3.3 contains another version of the color-blocks style sheet and HTML that uses z-index settings to alter the natural overlap of elements.