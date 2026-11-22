```
Billboard('billb', objects, 1, 500, 3000)
}
</script>
```

I laid out the HTML so that you can clearly see the three subobjects within the main containing object (with the ID 'billb'), which has its style display attribute set to 'hidden' so as not to show the subobjects.

In the `<script>` section, the containing object is given a solid 1-pixel border (which is not necessary but improves the look) and resized it to 320 by 100 pixels. The subobjects are then also resized to those dimensions so that all elements are the same, then `Show()` is called to re-enable the displaying of the container div, and then the `Billboard()` plug-in is called to start things.

Next, the onmouseover and onmouseout events of 'billb' are attached to the functions `pause()` and `resume()`. The `pause()` function needs only to pass the argument names of 'billb' to reference the container object and the value 'stop' in the `wait` argument. In this instance, all other arguments will be ignored, so they have been set to the empty string. The `resume()` function, however, should be identical to the initial call made to start the billboard in the first place.

As you pass your mouse over the billboard it will stop rotating, but it will resume once you move it away. Of course, the objects in this example are not linked to anything, but you will probably use this plug-in for advertising and make them clickable; you can even include forms within the objects.

> **Note** To place all the subobjects in the same location, they must start off lined up underneath each other in the browser. In the case of divs, this will already be the case, but spans and images may require a `<br />` tag placed after them to ensure the correct positioning. The `Billboard()` plug-in then subtracts the height of all previous objects to place each consecutive one over the first. Should you forget to line them all up this way, some of the objects will not display correctly, if at all.

# The Plug-in

```
function Billboard(id, objects, random, msecs, wait)
{
var len = objects.length
if (10(id).BB_Ready)
{
var h = 0
O(id).BB_Index = 0
O(id).BB_Ready = true
FadeOut(objects.slice(1), 1, 0)
for (j = 1 ; j < len ; ++j)
{
h -= H(objects[j-1]))
```