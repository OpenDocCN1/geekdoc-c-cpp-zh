the suffix of ++ then increments count after making the test so that it has its new value ready for the next time the subfunction is called. The statement looks like this:

```
if (count++ >= (msecs / INTERVAL))
{
    ...
}
```

If count is greater than or equal to msecs / INTERVAL, the object has reached its final destination and the animation is complete, so the following four lines of code (shown as ... in the previous if () segment) are executed:

```
O(id).SL_Flag = false
GoTo(id, tox, toy)
clearInterval(O(id).SL_ID)
if (typeof CB != 'UNDEF') eval(CB)
```

The first line sets the SL_Flag property of id to false to indicate no slide is running on id. Then a GoTo() call ensures that the object has ended in exactly the correct position, by passing it the values of tox and toy. This is necessary because the values of stepx and stepy will usually be floating point numbers and, therefore, the final location as calculated using them could be a tiny bit off. The tox and toy arguments for this call ensure that any imprecision is not an issue.

After this, the clearInterval() function is called with an argument of SL_ID, the property of id that was created from the result of calling setInterval(). This turns off the repeated interrupts.

Finally, any callback function contained in CB is evaluated with the eval() function, but only if the argument CB explained in Chapter 7) has a value.

# How To Use It

To slide an object from one place to another it must first be released from its default location by giving its style.position property a value such as 'absolute'. The following example moves an object from the coordinates 0,100 to 450,0 over the course of 1500 milliseconds (1.5 seconds):

```
<img id='globe' src='c1.gif'>

<script>
window.onload = function()
{
    Position('globe', ABS)
    Slide('globe', 0, 100, 450, 0, 1500, 0)
}
</script>
```

The HTML section displays an image and gives it the ID 'globe'. Then, in the <script> section, the image is given an 'absolute' position using the Position() plug-in and is then animated with a single call to Slide(). The final argument passed is for whether the animation is interruptible and, in this case, it is not.