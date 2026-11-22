This creates a green, 200 by 100-pixel rectangle with white text whose position is absolute (and the object is therefore movable). In the next plug-in, you'll see what happens if these values are changed and the saved state is restored.

# The Plug-in

```
```
function SaveState(id)
{
	O(id).Save_left = S(id).left
	O(id).Save_top = S(id).top
	O(id).Save_visibility = S(id).visibility
	O(id).Save_color = S(id).color
	O(id).Save_backgroundColor = S(id).backgroundColor
	O(id).Save_display = S(id).display
	O(id).Save_opacity = S(id).opacity
	O(id).Save_MozOpacity = S(id).MozOpacity
	O(id).Save_KhtmlOpacity = S(id).KhtmlOpacity
	O(id).Save_filter = S(id).filter
	O(id).Save_zIndex = S(id).zIndex
}
```
```

# RestoreState()

This is the partner plug-in for SaveState(). It will restore an object's major style settings to the way they were when they were saved. Figure 3-14 shows that the div created in the previous plug-in has been modified; its colors are different and it has been moved to the right. An alert box has popped up to let you see this before the RestoreState() plug-in is called to restore the div to its original state.

# About the Plug-in

This plug-in restores the style properties that have been saved using the SaveState() plug-in. It takes this argument:

+   * id The object whose style properties are to be restored

Figure 3-14 The SaveState() and RestoreState() plug-ins in action

![](bbox=[0.292, 0.713, 0.841, 0.913])