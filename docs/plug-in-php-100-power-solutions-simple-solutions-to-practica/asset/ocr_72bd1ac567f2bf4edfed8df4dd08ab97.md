Otherwise, if this is the first time the `id` object has been used by the `Deflate()` plug-in, there are some properties that need assigning, as follows:

```
else
{
    if (w) O(id).DF_OldW = W(id)
    if (h) O(id).DF_OldH = H(id)
    O(id).DF_Count = msecs / INTERVAL
}
```

In this section, the properties `DF_OldW` and `DF_OldH` are assigned the current width and height of the object so that they can be restored later—but only those dimensions that are to be resized have this value saved.

Also, the `DF_Count` property is assigned the result of `msecs / INTERVAL`, which is the number of steps in the animation. This variable will later count down one step at a time to zero (in the `DoDeflate()` subfunction), and each time its value will be multiplied by the values in `stepw` and/or `steph` to calculate the correct width and/or height of `id` for each step of the animation.

Next, some properties have to be assigned a certain value (whether or not this is the first time `id` has been used with this plug-in) by the following statements:

```
var stepw = O(id).DF_OldW / (msecs / INTERVAL)
var steph = O(id).DF_OldH / (msecs / INTERVAL)
```

```
S(id).overflow = HID
O(id).Deflated = true
O(id).DF_Flag = true
O(id).DF_Int = interruptible
O(id).DF_ID = setInterval(DoDeflate, INTERVAL)
```

First, the horizontal and vertical distances for each step of the animation are assigned to `stepw` and `steph`. This determines the amount of horizontal and vertical shrinkage required in each step to ensure the animation lasts `msecs` milliseconds.

The next statement ensures that the contents of the `id` object will not overflow its boundaries during resizing by setting the `style.overflow` property of `id` to `HID` (which stands for “hidden”). This is not an issue when resizing images, but it certainly is when the object is a div or span that contains multiple items such as text and images.

The `Deflated` property is then set to `true` to indicate the object’s current deflated/inflated state to this and other plug-ins, such as `DeflateToggle()`. The `DF_Flag` is also set to `true` to tell this and any other plug-ins that a `Deflate()` call is now in progress on `id`.

Next, `DF_Int` is given the value `interruptible` so that the plug-in is called again on `id` while the animation is still running, this value can be tested and, if not `true` or `1`, the plug-in will not be interrupted.

The final statement in this part of the code uses `setInterval()` to set up an interrupt call to `DoDeflate()` every `INTERVAL` milliseconds. The result of making this call is a value that can later be passed to `clearInterval()` to cancel the interrupts. It is saved in the `DF_ID` property of `id`.