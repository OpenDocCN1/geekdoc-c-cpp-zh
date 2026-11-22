| onmouseover | Event of each heading |
| onmouseout | Event of each heading |
| slice() | Function to return a subsection of an array |
| PopUp() | Plug-in to pop up an object |
| PopDown() | Function to pop down an object |
| PopToggle() | Function to toggle the popped state of an object |
| DoFoldingMenu() | Subfunction to perform the transition |

# How It Works

The first thing this plug-in does is pop down all the objects in the contents array except for the first one, which must remain popped up—and which has its PO_IsUp property set to true to indicate this, as follows:

```
PopDown(contents.slice(1), type, w, h, 1, 0)
O(contents[0]).PO_IsUp = true
```

The slice() function is used with a value of 1 to pass to PopDown() all elements from the second element onward (because the first element of an array is 0). The msecs argument to PopDown() is 1 so that the transition is set to take only 1 millisecond and is, therefore, virtually instantaneous.

Next, the headings and contents arrays are iterated though in a for() loop, using j as an index into them, like this:

```
for (var j = 0 ; j < headings.length ; ++j)
{
O(headings[j]).FO_C = contents[j]
S(headings[j]).cursor = 'pointer'
if (action == 'hover') O(headings[j]).onmouseover = DoFoldingMenu
else O(headings[j]).onclick = DoFoldingMenu
}
```

Each heading has its FO_C property assigned the object in the associated contents array. This will pop up and down the contents associated with a heading. Then each heading has it cursor property set to 'pointer', so that the mouse pointer will change when it passes over the heading.

After that the action argument is tested. If it is 'hover', the DoFoldingMenu() subfunction is attached to the current heading's onmouseover event so that it will be called up by passing the mouse over it. Otherwise, the subfunction is attached to the current heading's onclick event so that it will only be called up when the heading is clicked.

# The DoFoldingMenu Subfunction

Once all the various properties and events are set up for the plug-in, the DoFoldingMenu() subfunction will be called up whenever a change to the menus is required.