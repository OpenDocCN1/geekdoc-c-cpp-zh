```
<script>
window.onload = function()
{
    S('menu').backgroundColor = '#abcecb';
    S('menu').border
    = 'solid 1px';
    ContextMenu(document, 'menu', 'fade', 0, 0, 300)
}
</script>
```

The HTML section displays a simple heading and instructional sentence, followed by a span with the ID 'menu', which contains a few links. Of course, the links go nowhere because they only contain a # symbol, but they display as if they do.

The `<section>` section sets the background color of the menu, gives it a solid border, and then calls up `ContextMenu()` to prepare the browser for handling right-clicks.

You might want to play with this example by trying different style arguments such as 'inflate', 'zoom', and 'instant'. You can also play with the `w` and `h` arguments, as well as the timing in `msecs`.

Something else you can try is to create an object and attach the menu to that rather than the entire document. Or try making a couple of different menus for different objects—once you have this plug-in in your web toolkit, you are on your way to creating some highly dynamic and interactive websites.

# The Plug-in

```
function ContextMenu(id, contents, type, w, h, msecs)
{
    Locate(contents, ABS, -10000, -10000)
    PopDown(contents, type, 1, 1, 1, 0)
    O(id).oncontextmenu = ContextUp
}
```

```
function ContextUp()
{
    if (O(contents).PO_IsUp ||
        O(contents).FA_Flag ||
        O(contents).DF_Flag) return false

    var x = MOUSE_X
    var y = MOUSE_Y
    GoTo(contents, x, y)
    PopUp(contents, type, w, h, msecs, 1)
    S(contents).zindex = ZINDEX + 1
    O(id).Context_ID = setInterval(ContextDown, INTERVAL)
    return false
}
```

```
function ContextDown()
{
    if (MOUSE_X < x || MOUSE_X > (x + W(contents)) ||
        MOUSE_Y < y || MOUSE_Y > (y + H(contents)))
    {
        PopDown(contents, type, w, h, msecs, 1)
        clearInterval(O(id).Context_ID)
    }
}
```