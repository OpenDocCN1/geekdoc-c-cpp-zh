For example, to center all the flex items while stretching the first element to 100% of the height, as shown in Figure 10.7, you would use the following markup:

```
.container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
}
.flexItem:first-of-type {
    align-self: stretch;
}
```

![](bbox=[0.145, 0.345, 0.835, 0.455])

Figure 10.7. Overwriting an item's alignment with the align-self property

Flexbox makes it very easy to display content in a different order than the source order. The order property assigns elements to ordinal groups and determines in which order the elements appear. So what does that mean? You can assign integers to the flex items' order property, and the browser will display the items in ascending order instead of the markup's source order.

Let's say that you want the last item to come first, the first item to go last, and all the other flex items to follow the markup's source order as shown in Figure 10.8. You would write this:

```
.flexItem:first-of-type {
    order: 1;
}
```