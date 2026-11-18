
.container {
  display: flex | inline-flex;
}

display: flex;

![](img/2b138c20966528ff3745bbe6412f8a7f_270_0.png)

display: inline-flex;

![](img/2b138c20966528ff3745bbe6412f8a7f_270_1.png)

Figure 10.1. The display property set to flex and inline-flex

The flex-direction property defines the axis along which the flex items follow each other. A flex container has the default flex-direction of row, meaning that the flex items follow each other horizontally across the main axis or column. The alternative is to use a flex-direction of column, in which case the flex items flow vertically. These two directions can be reversed with row-reverse and column-reverse respectively, as shown in Figure 10.2:

.container {
  display: flex;
  flex-direction: row || column || row-reverse || column-reverse;
}

![](img/2b138c20966528ff3745bbe6412f8a7f_271_0.png)

Figure 10.2. The flex-direction property defines the flex items' axis

The flex-wrap property controls whether the flex container is single-line, multi-line, or multi-lined with each new line coming visually before the previous line with the values of nowrap, wrap, and wrap-reverse respectively. nowrap is the default. You can see the effects of the different flex-wrap property values in Figure 10.3:

.container {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap || wrap || wrap-reverse;
}

### flex-wrap: nowrap;

![](img/2b138c20966528ff3745bbe6412f8a7f_272_0.png)

### flex-wrap: wrap;

![](img/2b138c20966528ff3745bbe6412f8a7f_272_1.png)

### flex-wrap: wrap-reverse;

![](img/2b138c20966528ff3745bbe6412f8a7f_272_2.png)

Figure 10.3. The flex-wrap property defines whether flex items can spread across multiple lines

We're provided a shorthand of flex-flow for the flex-direction and flex-wrap properties:

```css
.container {
  display: flex;
  flex-flow: row nowrap;
}
```

The justify-content property defines how flex items are laid out on the current line, as shown in Figure 10.4. The default is flex-start, which groups items to the left of the line (or the top, if flex-direction is set to column). flex-end groups the items to the right of the line (or bottom, if flex-direction is set to column), while center groups the items in the center of the line. space-between will push the first item to the left or top, and the last item to the right or bottom, with equal space in between all the items. The space-around value divides the white space equally between all the items, including around the first and last items:

```
justify-content: flex-start || flex-end || center || space-between || space-around; }
```

### justify-content: flex-start;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_0.png)

### justify-content: flex-end;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_1.png)

### justify-content: center;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_2.png)

### justify-content: space-between;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_3.png)

### justify-content: space-around;

![](img/2b138c20966528ff3745bbe6412f8a7f_274_4.png)

Figure 10.4. Examples of the justify-content property

## Mind Your Margins

Make sure the flex items, or children of the container, don't have margin set to auto. If they do, it will appear as if the justify-content were set to space-around.

While justify-content allows us to align items along the direction axis (left to right for row and top to bottom for column), the align-items property defines how flex items are laid out across the opposite axis, as shown in Figure 10.5. When flex-direction is set to row, flex-start will place the flex items flush to the top of the container, flex-end to the bottom, center will center the items vertically, while the default, stretch, will stretch the items so that they’re all equal height—taking up 100% of the height when there’s a single row. The last value, baseline, usually appears to be the same as flex-start, though it isn’t really the case: items are aligned along their baselines:

.container {
  display: flex;
  flex-flow: row nowrap;
  justify-content: space-between;
}

```
align-items: flex-start || flex-end || center || stretch ||
baseline;
}
```

![](img/2b138c20966528ff3745bbe6412f8a7f_276_0.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_1.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_2.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_3.png)

![](img/2b138c20966528ff3745bbe6412f8a7f_276_4.png)

Figure 10.5. The different values of the align-items property

The flexbox layout specification also allows styling of the flex items. You can override the align-items property for individual flex items by setting the align-self property on that single flex item individually, with the value of auto, flex-start, flex-end, center, baseline, or stretch, as shown in Figure 10.6:

.container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: stretch;
}
.flexItem:first-of-type {
  align-self: auto || flex-start || flex-end || center || baseline
       || stretch;
}

align-self: auto;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_0.png)

align-self: flex-start;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_1.png)

align-self: flex-end;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_2.png)

align-self: center;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_3.png)

align-self: baseline;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_4.png)

align-self: stretch;

![](img/2b138c20966528ff3745bbe6412f8a7f_277_5.png)

Figure 10.6. Different values of the flex item's align-self property

For example, to center all the flex items while stretching the first element to 100% of the height, as shown in Figure 10.7, you would use the following markup:

.container {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
}
.flexItem:first-of-type {
  align-self: stretch;
}

![](img/2b138c20966528ff3745bbe6412f8a7f_278_0.png)

Figure 10.7. Overwriting an item's alignment with the align-self property

Flexbox makes it very easy to display content in a different order than the source order. The order property assigns elements to ordinal groups and determines in which order the elements appear. So what does that mean? You can assign integers to the flex items' order property, and the browser will display the items in ascending order instead of the markup's source order.

Let's say that you want the last item to come first, the first item to go last, and all the other flex items to follow the markup's source order as shown in Figure 10.8. You would write this:

.flexItem:first-of-type {
  order: 1;
}

.flexItem:last-of-type {
  order: -1;
}

![](img/2b138c20966528ff3745bbe6412f8a7f_279_0.png)

Figure 10.8. Employing the order property to change the order of appearance

Because the default value of order is 0, the flex item with a value less than 0 will be placed first, and the flex items with values greater than 0 will go last. If different flex items have different order values, the browser will display them in order starting with the lowest value, unless the order is reversed with a container with a flex-direction reversing value.

The order values of the multiple flex items don't need to be unique. If two or more flex items have the same order value—as flex items two, three, and four do in our case (they all have the default value of 0)—the browser will display the items with the same order value in the order in which they appear in the source markup.

> **order Only Affects Visual Rendering**
> 
> In using the order property, the display order is independent of the source code order for visual rendering only. Assistive technology and tabbed navigation are not impacted by the use of order, and maintain the source order.

The flex property is shorthand for flex-grow, flex-shrink, and flex-basis, in that order.

flex-grow defines how the flex item should grow if there is room. It’s a unitless value for each item that defines the proportion or ratio that the particular element should occupy within the flex container.

Some examples of flex-grow are shown in Figure 10.9. If all items have flex-grow set to 1, every child will be set to an equal size inside the container. If you were to
