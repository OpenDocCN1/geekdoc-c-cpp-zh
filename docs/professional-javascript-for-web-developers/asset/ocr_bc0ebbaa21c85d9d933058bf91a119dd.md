that's being dragged, so it is repositioned appropriately. The mouseup case simply resets dragging to null, which effectively negates the mousemove event.

There are two public methods on DragDrop: enable() and disable(), which simply attach and detach all event handlers, respectively. These methods provide an additional measure of control over the drag-and-drop functionality.

To use the DragDrop object, just include it on a page and call enable(). Drag and drop will automatically be enabled for all elements with a class containing “draggable”, as in this example:

```
<div class="draggable" style="position:absolute; background:red">< /div>
```

Note that for drag and drop to work with an element, it must be absolutely positioned.

# Fixing Drag Functionality

When you try out this example, you’ll notice that the upper-left corner of the element always lines up with the cursor. The result is a little jarring to users, because the element seems to jump when the mouse begins to move. Ideally, the action should look as if the element has been “picked up” by the cursor, meaning that the point where the user clicked should be where the cursor remains while the element is being dragged (see Figure 22-4).

![](bbox=[0.52, 0.39, 0.88, 0.54])

Some additional calculations are necessary to achieve the desired effect. To do so, you need to calculate the difference between the upper-left corner of the element and the cursor location. That difference needs to be determined when the mousedown event occurs, and carried through until the mouseup event occurs. By comparing the clientX and clientY properties of event to the offsetLeft and offsetTop properties of the element, you can figure out how much more space is needed both horizontally and vertically (see Figure 22-5).

In order to store the differences in the x and y positions, you need a couple more variables. These variables, diffX and diffY, need to be used in the onmousemove event handler to properly position the element, as shown in the following example:

```
var DragDrop = function(){
    var dragging = null,
        diffX = 0,
        diffY = 0;

    function handleEvent(event){
        //get event and target
```

![](bbox=[0.58, 0.56, 0.88, 0.8])