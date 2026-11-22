The `&nbsp;` entity is there to separate the text from the border, which it otherwise runs into. The `Locate()` call sets the `test` div to an `absolute` position using the global variable `ABS` for shortcut. It also locates the div at the position 20,20. The `Resize()` call then turns the div into a 100 by 100-pixel square. Then, in this example, rather than using colors to make the div easy to see, the div has been given a solid border with a call to `S()`. Finally, a call is made to `CenterX()` and the div is centered horizontally.

# The Plug-in

```
function CenterX(id)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
        CenterX(id[j])
    }
    return
}
S(id).left = Px(Math.round((GetWindowWidth() - W(id)) / 2 + SCROLL_X)
```

# CenterY()

This is the partner plug-in to `CenterX()`, which enables you to center an object vertically. Figure 4-11 shows a div that has been centered using this plug-in.

# About the Plug-in

This plug-in centers an object (or objects) on a vertical axis. It requires the following argument:

+   - id An object, an object ID, or an array of objects or object IDs

![](bbox=[0.22, 0.62, 0.77, 0.88])

Figure 4-11 Centering a div vertically