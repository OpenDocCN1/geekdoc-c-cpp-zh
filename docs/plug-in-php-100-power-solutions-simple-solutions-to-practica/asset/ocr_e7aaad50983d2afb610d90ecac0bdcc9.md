removed from the beginning of the string and added to the end. If scrolling right, characters are removed from the end of the string and added to the beginning, like this:

```
if (dir == LT) copy = copy.substring(1) + copy[0]
else copy = copy[len - 1] + copy.substr(0, len - 1)
```

Another test must then be made due to differences between browsers. If the browser supports the innerText property of an object, then that is assigned the value in copy; otherwise, the textContent property is assigned the value, as follows:

```
if (o(id).innerText) O(id).innerText = copy
else O(id).textContent = copy
```

Next, an if() statement increments ctrl. If the incremented value equals the value in len, then the contents of the statement are executed because a full scroll has completed; otherwise, the function returns to be called again in freq milliseconds. The code looks like this:

```
if (++ctrl == len)
```

Inside the statement, ctrl is reset to 0, ready for the next scroll (if there is one). Then ctrl2 is incremented in another if() statement. If that value equals the one in the argument number, all scrolling is complete, and the TS_Flag property of id is set to false and the repeated interrupts are stopped with a call to clearInterval(), like this:

```
ctrl = 0
if (++ctrl2 == number)
{
O(id).TS_Flag = false
clearInterval(id)
}
```

# How To Use It

To use this plug-in, you pass it an object, such as a div or span that has some text in it, tell it whether to scroll left or right, and decide how many times the scroll should repeat and how long it should take.

Here's an example that creates two divs with different sentences in the HTML section, and then in the <script> section scrolls them in different directions, a different number of times, and at differing speeds:

```
<font face='Verdana' size='5'>
<div id='t1'>The quick brown fox jumps over the lazy dog.</div><br />
<div id='t2'>My hovercraft is full of eels.</div>
</font>
```

```
<script>
window.onload = function()
```