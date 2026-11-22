Next, four style properties are set to give the first div a mouse pointer cursor, to give a little padding to the image, to provide a 1 pixel border between the header and the content, and to set the text to full justification. None of these are necessary, but they are included to show how you can add a little styling from JavaScript as easily as you can from a <style> section of HTML.

Finally, the onclick event of the div is set to call the BrowserWindow() plug-in.

> Note Because I used a table as the container object for this pop-up, it does not handle the 'deflate' or 'zoom' transitions at all well, since table dimensions are fixed and will not collapse on demand. If you wish to create a pop-up window that uses either of these transition types, you will need to build your container object using divs, spans, and CSS.

# The Plug-in

```
function BrowserWindow(id, headerid, closed, x, y, bounds,
    type, w, h, msecs, interruptible)
{
    Goto(id, x, y)
    PopUp(id, type, w, h, msecs, interruptible)

    var browserw = GetWindowWidth()
    var browserh = GetWindowHeight()
    var borderw = NoPx(S(id).borderLeftWidth) +
        NoPx(S(id).borderRightWidth)
    var borderh = NoPx(S(id).borderTopWidth) +
        NoPx(S(id).borderBottomWidth)
    var popupw = W(id)
    var popuph = H(id)

    S(closed).cursor = 'pointer'
    O(id).onclick = BWToFront
    O(closed).onclick = BWCloseWindow
    O(headerid).onmousedown = BWMove

    PreventAction(headerid, 'select', true)
    PreventAction(closed, 'select', true)

function BWToFront()
{
    S(id).zIndex = ++ZINDEX
}

function BWCloseWindow()
{
    PopDown(id, type, w, h, msecs, interruptible)
}

function BWMove()
{
    BWToFront()
    S(headerid).cursor = 'move'
}
```