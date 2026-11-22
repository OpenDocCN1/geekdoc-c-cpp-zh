```
if (where[i] == TP || where == BM)
S(items[j]).verticalAlign = where
else O(items[j]).align = where
```

If the argument where has either of the values 'top' or 'bottom' (tested by the global variables TP and BM), then the verticalAlign style property of the element is set to the value in where. Otherwise, where must have a value of either 'left' or 'right' so the align property of the element is given that value.

Next, each element's original width and height is extracted from the W() and H() plug-ins and placed in the local variables oldw and oldh, like this:

```
var oldw = W(items[j])
var oldh = H(items[j])
```

After that, the cursor to display whenever the mouse is over an element is set to 'pointer' and several properties are created, as follows:

```
S(items[j]).cursor = 'pointer'
O(items[j]).DB_Parent = id
O(items[j]).DB_Where = where
O(items[j]).DB_OldW = oldw
O(items[j]).DB_OldH = oldh
O(items[j]).DB_NewW = Math.round(oldw + oldw * increase / 100)
O(items[j]).DB_NewH = Math.round(oldh + oldh * increase / 100)
```

This causes information about the element and the containing object it located within to be stored as new properties of the elements. These properties can then be referenced by the following DockUp() and DockDown() subfunctions and also be referenced from within the Zoom() plug-in which this one relies on.

First, the id object is copied to the DB_Parent property. Next, the value in where is copied so that Zoom() will know where to place the element as it zooms, and oldw and oldh are added as properties to tell Zoom() where to zoom up from. The width and height that an element should be zoomed up to are also calculated by increasing the original width and height by the percentage value in increase and placed in the DB_NewW and DB_NewH properties.

The final two statements in this loop attach the DockUp() and DockDown() subfunctions to the element's onmouseover and onmouseout events, respectively, as follows:

```
O(items[j]).onmouseover = DockUp
O(items[j]).onmouseout = DockDown
```

Finally, in the setup section of code, the containing object id is moved to the edge indicated by the value in where, like this:

```
GoToEdge(id, where, 50)
```

# The DockUp() and DockDown() Subfunctions

These two functions trigger either the popping up or the popping down of an element by passing the various properties of the pseudo object this to the Zoom() plug-in; this being a keyword that represents the object that triggered the event that called the function.