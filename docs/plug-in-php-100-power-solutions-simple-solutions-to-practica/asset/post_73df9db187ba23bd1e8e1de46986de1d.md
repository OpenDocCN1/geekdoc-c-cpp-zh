
## The DoBillboard() Subfunction

This function starts by setting the BB_Flag property of id to true to indicate that the billboard is running:

```
O(id).BB_Flag = true
```

It then checks the BB_Stop property of id to see whether it can continue or should stop:

```
if ( O(id).BB_Stop )
{
    O(id).BB_Flag = false
    clearTimeout( O(id).BB_ID )
    return
}
```

If BB_Stop is true, then a request has been made to stop the transition, so the function will reset BB_Flag to false, stop any timeout that is due, and return. No more interruptions will occur on it, unless the plug-in is called again—at which time the transitions pick up from where they left off. This allows you to, for example, pause the transitions if the mouse passes over an object and resume them again when it leaves.

Otherwise, the function continues running and the next thing to happen is the currently displayed object gets faded out:

```
else FadeOut( objects[ O(id).BB_Index ], msecs, 0 )
```

Then, if the argument random is true (or 1), the subsequent object to display should be selected at random, which is done by this code:

```
var rand = O(id).BB_Index
while ( rand == O(id).BB_Index )
    rand = Math.floor( Math.random() * len )
O(id).BB_Index = rand
```

Here rand is assigned the value of the O( id ).BB_Index property, which points to the currently displayed object. Then a while() statement repeatedly selects random numbers, placing them in the variable rand, until it is not the same as O( id ).BB_Index. This ensures that the next object displayed in the billboard won't be the same as the current one.

Once a value is found, it is placed in O( id ).BB_Index. Otherwise, if random is not true, the objects are displayed in sequential order and O( id ).BB_Index is incremented. If it becomes greater than the number of items in the objects array, it is reset to 0 (using the % operator):

```
else O(id).BB_Index = ++O(id).BB_Index % len
```

At this point, O( id ).BB_Index represents the next object to be displayed, so a call is made to the FadeIn() plug-in to fade it in:

```
FadeIn( objects[ O(id).BB_Index ], msecs, 0 )
```

Finally, any currently pending interrupt is cancelled and another interrupt is set up to call the subfunction again in msecs + wait milliseconds, giving enough time for both the fade transition and the wait period to pass:

```
clearTimeout(O(id).BB_ID)
O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
```

## How to Use It

To use this plug-in, you need to first prepare a containing object to hold all the items that will be rotated in the billboard. Then place the subobjects within it, and you're ready to call the plug-in from JavaScript.

Here's an example that combines the divs used in Plug-In 67, RollOver(), with a new image of the same dimensions:

```
<div id='billb' style='display:none'>

<div id='b1'><img id='p1' src='palace.png' align='left' style=
'padding-right:10px'>For sale: 600 room, 300 year old central London
house, located close to all the amenities, right in the heart of
Westminster city.</div>

<div id='b2'><img id='p2' src='plan.png' align='right' style=
'padding-left:10px'>829,818 sq ft: Historical setting, famous
residents, exquisitely decorated throughout. Phone 555 1234 for more
details.</div>

<img id='b3' src='london.png' />
</div>

<script>
window.onload = function()
{
S('billb').border = 'solid 1px'
Resize('billb', 320, 100)
objects = Array('b1', 'b2', 'b3')
Resize(objects, 320, 100)
S('objects').backgroundColor = '#ffffff'
Show('billb')
Billboard('billb', objects, 1, 500, 3000)

O('billb').onmouseover = pause
O('billb').onmouseout = resume

function pause()
{
 Billboard('billb', '', '', '', 'stop')
}

function resume()
{
Billboard('billb', objects, 1, 500, 3000)
}
</script>
```

I laid out the HTML so that you can clearly see the three subobjects within the main containing object (with the ID 'billb'), which has its style display attribute set to 'hidden' so as not to show the subobjects.

In the `<script>` section, the containing object is given a solid 1-pixel border (which is not necessary but improves the look) and resized it to 320 by 100 pixels. The subobjects are then also resized to those dimensions so that all elements are the same, then `Show()` is called to re-enable the displaying of the container div, and then the `Billboard()` plug-in is called to start things.

Next, the onmouseover and onmouseout events of 'billb' are attached to the functions `pause()` and `resume()`. The `pause()` function needs only to pass the argument names of 'billb' to reference the container object and the value 'stop' in the `wait` argument. In this instance, all other arguments will be ignored, so they have been set to the empty string. The `resume()` function, however, should be identical to the initial call made to start the billboard in the first place.

As you pass your mouse over the billboard it will stop rotating, but it will resume once you move it away. Of course, the objects in this example are not linked to anything, but you will probably use this plug-in for advertising and make them clickable; you can even include forms within the objects.

> **Note** To place all the subobjects in the same location, they must start off lined up underneath each other in the browser. In the case of divs, this will already be the case, but spans and images may require a `<br />` tag placed after them to ensure the correct positioning. The `Billboard()` plug-in then subtracts the height of all previous objects to place each consecutive one over the first. Should you forget to line them all up this way, some of the objects will not display correctly, if at all.

## The Plug-in

```
function Billboard(id, objects, random, msecs, wait)
{
var len = objects.length
if (O(id).BB_Ready)
{
var h = 0
O(id).BB_Index = 0
O(id).BB_Ready = true
FadeOut(objects.slice(1), 1, 0)
for (j = 1 ; j < len ; ++j)
{
h -= H(objects[j-1])
Locate(O(objects[j]), REL, 0, h)
}
}

O(id).BB_Stop = (wait == 'stop') ? true : false
if (O(id).BB_Stop && O(id).BB_Flag)
    O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)

function DoBillboard()
{
    O(id).BB_Flag = true

    if (O(id).BB_Stop)
    {
        O(id).BB_Flag = false
        clearTimeout(O(id).BB_ID)
        return
    }
    else FadeOut( objects[O(id).BB_Index ], msecs, 0)

    if (random)
    {
        var rand = O(id).BB_Index
        while (rand == O(id).BB_Index )
            rand = Math.floor(Math.random() * len)
        O(id).BB_Index = rand
    }
    else O(id).BB_Index = ++O(id).BB_Index % len

    FadeIn( objects[O(id).BB_Index ], msecs, 0)
    O(id).BB_ID = setTimeout(DoBillboard, msecs + wait)
}
```

## 80 GoogleChart()

Among many other products, Google offers a great program for creating and displaying charts. However, to make the best use of it there are many options you need to set up and a lot of documentation to be read. This plug-in distills the main features of the service into a set of basic arguments you can pass to it, making the service extra easy to use. Figure 10-4 shows the plug-in being used to display a 3-D pie chart.

### About the Plug-in

This plug-in takes in a container such as a div or span and inserts an image into it, which it fetches from the Google Charts service. It requires the following arguments:

- id An object or object ID—this cannot be an array
- title The chart title
- tcolor The title color

Figure 10-4 This plugin makes it easy to create charts from collections of data.

![](img/faacab81da20861e0f8059a56e67dfa4_336_0.png)

- tsize The title font size
- type The type of chart, any of 'line', 'vbar', 'hbar', 'gometer', 'pie', 'pie3d', 'venn', or 'radar'—see Table 10-1 for more details (and see Figure 10-5 for some example chart types)
- bwidth The bar width if the chart is a bar chart
- labels A string of data labels, separated by | characters
- legends A string of data legends, separated by | characters
- colors A string of colors, one for each item of data, in six digit hex values, separated by commas
- bgfill The background fill color as a six-digit hex string
- data The data, as a string of numeric values, separated by commas

Table 10-1 The Supported Values for the `type` Argument and the Charts They Create

| Type value | Chart type |
| :--- | :--- |
| 'line' | Standard line chart |
| 'vbar' | Vertical bar chart |
| 'hbar' | Horizontal bar chart |
| 'gometer' | Google Go Meter |
| 'pie' | Standard pie chart |
| 'pie3d' | 3D pie chart |
| 'venn' | Venn diagram |
| 'radar' | Radar chart |
