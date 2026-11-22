```
function DoZoom()
{
    if (w) O(id).ZO_W = Math.round(fromw + stepw * O(id).ZO_Count)
    if (h) O(id).ZO_H = Math.round(fromh + steph * O(id).ZO_Count)

    Resize(id, O(id).ZO_W, O(id).ZO_H)

    var midx = O(id).ZO_X + Math.round((maxw - O(id).ZO_W) / 2)
    var midy = O(id).ZO_Y + Math.round((maxh - O(id).ZO_H) / 2)

    if (pad > 0) ZoomPad(Math.max(fromw, tow),
    Math.max(fromh, toh), O(id).ZO_W, O(id).ZO_H)
    else if (pad == -1) GoTo(id, midx, midy)

    if (O(id).DB_Parent)
    GoToEdge(O(id).DB_Parent, O(id).DB_Where, 50)

    if (+O(id).ZO_Count >= (msecs / INTERVAL))
    {
    var endx = O(id).ZO_X + Math.round((maxw - tow) / 2)
    var endy = O(id).ZO_Y + Math.round((maxh - toh) / 2)
    O(id).ZOFlag = false

    Resize(id, tow, toh)
    clearInterval(O(id).ZO_IID)

    if (pad > 0) ZoomPad(fromw, fromh, tow, toh)
    else if (pad == -1) GoTo(id, endx, endy)

    if (O(id).DB_Parent)
    GoToEdge(O(id).DB_Parent, O(id).DB_Where, 50)
    if (typeof CB != UNDEF) eval(CB)
    }
}
```

```
function ZoomPad(frw, frh, padw, padh)
{
    var left = Math.max(0, frw - Math.round(padw)) / 2
    var right = left
    var top = Math.max(0, frh - Math.round(padh)) / 2
    var bottom = top

    if (left != Math.floor(left))
    {
    left = Math.floor(left)
    right = left + 1
    }

    if (top != Math.floor(top))
    {
    top = Math.floor(top)
    bottom = top + 1
    }
}
```