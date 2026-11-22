+   • **toh** The height to which the object should be zoomed
+   • **msecs** The number of milliseconds the animation should take
+   • **pad** If greater than 0, the object will be padded with CSS padding (so that it always keeps the same dimensions); otherwise, if it is -1, no padding is required and `id` may not be moved during a zoom. If `pad` is 0 or null then, as well as not applying padding, the object will be moved during resizing so as to remain centered.
+   • **interruptible** If true (or 1), this plug-in can be interrupted by a new call on the same object; otherwise, if `false` (or 0), the call is uninterruptible

# ## Variables, Arrays, and Functions

| Variable | Description |
| :--- | :--- |
| `j` | Local variable for indexing into `id` if it is an array |
| `tox` | Local variable containing the final horizontal offset |
| `toy` | Local variable containing the final vertical offset |
| `midx` | Local variable containing the horizontal center offset |
| `midy` | Local variable containing the vertical center offset |
| `width1` | Local variable containing the amount of padding for the left of the object |
| `width2` | Copy of `width1` containing the amount of padding for the right of the object |
| `height1` | Local variable containing the amount of padding for the top of the object |
| `height2` | Copy of `height1` containing the amount of padding for the bottom of the object |
| `stepw` | Local variable containing the amount of change in width for each step |
| `steph` | Local variable containing the amount of change in height for each step |
| `INTERVAL` | Global variable containing the value 30 |
| `HID` | Global variable containing the value 'hidden' |
| `ZO_W` | Property of `id` containing its current width |
| `ZO_H` | Property of `id` containing its current height |
| `ZO_Flag` | Property of `id` set to `true` if a zoom is in progress |
| `ZO_Int` | Property of `id` set to `true` if a zoom may be interrupted |
| `ZO_Count` | Property of `id` containing the current frame number of the animation |
| `ZO_IID` | Property of `id` containing the value required to cancel the interrupts with `clearInterval()` |