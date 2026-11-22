
the ship down when it reaches the center of the browser and then pause for 1 second before zooming it back again to resume its journey.

## About the Plug-in

This plug-in pauses between commands in a chain for the length of time specified. It takes the following argument:

- wait Length of time to pause in milliseconds

## Variables, Arrays, and Functions

| setTimeout() | Function to create a single interrupt at some point in the future |
| NextInChain() | Plug-in to run the next command in a chain (if there is one) |

## How It Works

This plug-in is quite straightforward. It simply makes a call to the SetTimeout() function to make it call the NextInChain() plug-in after wait milliseconds have expired.

Because commands within a chain are linked together via the NextInChain() plug-in, this is the only means by which the next command in a chain can be run. By setting the timeout to occur at a future time, the chain will not continue execution until that timeout occurs and NextInChain() is called.

Unlike the SetInterval() function, setTimeout() sets up a single interrupt and then forgets all about it once it has occurred, so there is no need to clear it.

## How To Use It

To use this plug-in, insert a string such as the following, which will create an event 1.5 seconds in the future to resume execution of the chain, into an array of chain commands:

> "Pause(1500) "

Here's a fun example that illustrates the use of Pause() by zooming down the ship in the previous plug-in, While(), when it reaches the center of the browser, then pausing for a second before zooming it back in again, letting the ship continue on its course:

```
<div id="sea"><div>
<img id="ship" src='ship.png' />
<script>
window.onload = function()
{
    width = GetWindowWidth()
    height = GetWindowHeight()
    x = width - 200
    y = height - 150
    mid = width / 2 - 100
    Locate('sea', ABS, 0, height - 50)
    Resize('sea', width, 50)
    $(document.body).backgroundColor = '#b7d4dc';
    $('sea').backgroundColor = '#90a5a6';
    Locate('ship', ABS, 0, y)

    While('KEY_PRESS != \n ""',
    Array(
    "FadeIn('ship', 500, 0)",
    "InsVars('Slide('ship', 0, 0, #1, #2, #1, 2500,0)', y, mid)",
    "ZoomDown('ship', 1, 1, 250, 0, 0)",
    "Pause(1000)",
    "ZoomRestore('ship', 1, 1, 250, 0, 0)",
    "InsVars('Slide('ship', #1, #2, #3, #2, 2500,0)', mid, y, x)",
    "FadeOut('ship', 500, 0)",
    InsVars("CallBack('goto('\\ship\\', 0, #1)')", y)
    )
    )
</script>
```

The changes from the previous example are highlighted in bold. As you can see, the main difference is the insertion of a call to Pause() between calls to ZoomDown() and ZoomRestore(). The Slide() command for moving the ship has also been split into two halves, and variable mid is used for the midpoint of the ship's journey.

> NOTE Where you already know values and they do not require calculating with an expression (or taking them from a variable), there is no need to use the InsVars() plug-in to insert them into a string because you can simply put the values in the string yourself, as I did with the FadeIn(), ZoomDown(), Pause(), ZoomRestore(), and FadeOut() calls.

## The Plug-in

```
function Pause(wait)
{
setTimeout("NextInChain()", wait)
}
```

## WaitKey()

This plug-in is useful for inserting a pause in a chain that waits until a key is pressed. In Figure 7-5, the chain has been paused and is using this plug-in to wait for a keypress.

## About the Plug-in

This plug-in halts execution of a chain until a key is pressed. It requires no arguments.

### Figure 7-5

A chain waits for a keypress

![](img/faacab81da20861e0f8059a56e67dfa4_223_0.png)

## Variables, Arrays, and Functions

| KEY_PRESS | Global variable containing the value of the last key pressed |
| INTERVAL | Global variable containing the value 30 |
| GetLastKey() | Plug-in to return the value of the last key pressed |
| NextInChain() | Plug-in to run the next command in a chain |
| DoWaitKey() | Subfunction to wait for a keypress before allowing a chain to continue execution |
| SetTimeout() | Function to create a single call to another function at a future time |

## How It Works

This plug-in first calls the GetLastKey() function, which removes any key that has been pressed and leaves the global variable KEY_PRESS containing the empty string. Next, the setTimeout() function is called to create an interrupt call to the DoWaitKey() subfunction in INTERVAL milliseconds. Here is the code for these two statements:

```
GetLastKey()
setTimeout(DoWaitKey, INTERVAL)
```

When the DoWaitKey() subfunction is called, it checks the value of KEY_PRESS and, if it is no longer the empty string, the NextInChain() plug-in is called to allow the next command in a chain to run (if there is one).

Otherwise, if no key has been pressed, another call to setTimeout() is made, which calls DoWaitKey() after another INTERVAL milliseconds to see if a key has been pressed, using this code:

```
if (KEY_PRESS == '') NextInChain()
else setTimeout(DoWaitKey, INTERVAL)
```

Therefore, if there is a keypress, after calling NextInChain() the subfunction returns and will not be called again unless a new call is made to WaitKey(), otherwise DoWaitKey() will be repeatedly called every INTERVAL milliseconds until a key is pressed.

## How To Use It

To use this plug-in, you will need to insert it as a string within an array of chain commands, as follows:

```
"WaitKey()"
```

You can then choose to ignore the key that was pressed or have a later command in the chain use the GetLastKey() plug-in to return the key and use it.

The following example replaces the somewhat zany zooming down and back up of the previous example in the Pause() plug-in section, with a “Press any key” message that fades in, waits for a keypress, and then fades out again—allowing the ship to sail on its way:

```
<div id='sea'></div>
<img id='ship' src='ship.png' />
<span id='note'><font size='5'>Press any key</font></span>
```

```
<script>
window.onload = function()
{
    width = GetWindowWidth()
    height = GetWindowHeight()
    x = width - 200
    y = height - 150
    mid = width / 2 - 100

    Locate('sea', ABS, 0, height - 50)
    Resize('sea', width, 50)
    $(document.body).backgroundColor = '#b7d4dc'
    $('sea').backgroundColor = '#f90a5a'
    Locate('ship', ABS, 0, y)
    Locate('note', ABS, 0, y + 115)
    CenterX('note')
    Opacity('note', 0)

    While('KEY_PRESS' != '',
    Array(
        "FadeIn('ship', 500, 0)",
        "InsVars('Slide('ship', 0, 0, #1, #2, #1, 2500,0)", y, mid),
        "FadeIn('note', 1000, 0)",
        "WaitKey()",
        "FadeOut('note', 1000, 0)",
        "InsVars('Slide('ship', #1, #2, #3, #2, 2500,0)", mid, y, x),
        "FadeOut('ship', 500, 0)",
        "InsVars('CallBack('GoTo('\\ship\\', 0, #1')')", y)
    ))
}
</script>
```

The differences between this and the last example are highlighted in bold. In the HTML section, a new span has been added with the message text. In the <script> section, the span is moved to the location where it will later be displayed, and its opacity is set to zero to make it invisible.

Finally, within the chain of commands the previous zoom instructions have been replaced with calls to FadeIn(), WaitKey(), and FadeOut().

If you press any key except the space bar when the message is displayed, the ship will then proceed on its way and continue repeating in a loop. However, if the key you press is the space bar, then the expression at the start of the While() command will evaluate to true, and the chain will stop repeating.

## The Plug-in

```
function WaitKey()
{
  GetLastKey()
  setTimeout(DoWaitKey, INTERVAL)
}

function DoWaitKey()
{
  if (KEY_PRESS != '') NextInChain()
  else setTimeout(DoWaitKey, INTERVAL)
}
```

## Flip()

This plug-in provides a professional flip effect that will appear to spin an object around to reveal its reverse side. Three different spin effects are provided, making this a great way to provide interesting visual effects and offer more information on your web pages.

In Figure 7-6, the photograph of Albert Einstein is attached to a mouse event so that when the mouse passes over the image, it flips to reveal more information. It's not possible to show you the effect in the medium of a book, but think of the image as a trading or similar type of card with a picture on the front and further information on the back. Figure 7-7 shows the “reverse” of the image as the mouse is held over it.

![](img/faacab81da20861e0f8059a56e67dfa4_225_0.png)

Figure 7-6
The image in this web page is reversible when moused over.
