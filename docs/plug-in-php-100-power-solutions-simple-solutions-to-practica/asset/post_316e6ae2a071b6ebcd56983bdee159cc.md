
{
TextScroll('t1', LT, 2, 1000)
TextScroll('t2', RT, 1, 2000)
}
</script>

The divs have IDs of t1 and t2, respectively, and the LT and RT arguments are global variables with the values 'left' and 'right'.

### The Plug-in

```
function TextScroll(id, dir, number, msecs)
{
 if (id instanceof Array)
 {
 for (var j = 0 ; j < id.length ; ++j)
 TextScroll(id[j], dir, number, msecs)
 }
 return
}

if (O(id).TS_Flag) return
else O(id).TS_Flag = true

var copy = Html(id)
var len = copy.length
var freq = Math.round(msecs / len)
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextScroll, freq)

function DoTextScroll()
{
 if (dir == LT) copy = copy.substr(1) + copy[0]
 else copy = copy[len - 1] + copy.substr(0, len - 1)

 if (O(id).innerText) O(id).innerText = copy
 else O(id).textContent = copy

 if (++ctrl == len)
 {
 ctrl = 0

 if (++ctrl2 == number)
 {
 O(id).TS_Flag = false
 clearInterval(iid)
 }
 }
}
```

## TextType()

This plug-in emulates an old-fashioned typewriter or a teletype machine by outputting the text contents of an object one character at a time, over a period of time specified by you. Figure 9-2 shows a phrase being displayed with this plug-in.

### About the Plug-in

This plug-in takes an object that contains text and then displays it one character at a time. It requires the following arguments:

- id An object, object ID, or array of objects and/or object IDs
- number The number of times to repeat the process, with 0 indicating infinite repeats
- msecs The number of milliseconds it should take to type out the text

| Variable/Function | Description |
|---|---|
| j | Local variable that iterates through id if it is an array |
| html | Local variable containing the HTML content of id |
| len | Local variable containing the length of html |
| freq | Local variable containing the period in milliseconds between each call to DoTextType() |
| ctrl, ctrl2 | Local counters for counting the characters in a string and the number of scroll iterations |
| iid | Local variable returned from the call to setInterval(), to be used when calling clearInterval() |
| str | Substring of html used for displaying the characters so far "typed" |
| innerText | Property of id in non-Firefox browsers containing the object's text |
| textContent | Property of id in Firefox browsers containing the object's text |
| TT_Flag | Property of id that is true when a call to TextType() is already in progress on it |
| Math.round() | Function to turn a floating point number into an integer |
| substr() | Function to return a substring |
| setInterval() | Function to start repeating interrupts |
| clearInterval() | Function to stop repeating interrupts |
| html() | Plug-in to return the HTML content of an object |
| DoTextType() | Subfunction to perform the "typing" |

![](img/faacab81da20861e0f8059a56e67dfa4_292_0.png)

FIGURE 9-2 You can emulate a teletype machine or typewriter with this plug-in.

### How It Works

This plug-in begins by iterating through `id` if it is an array, recursively calling itself to individually process each element, like this:

```
if ( id instanceof Array )
{
    for ( var j = 0 ; j < id.length ; ++j )
        TextType( id[j], number, msecs )
    return
}
```

The `TT_Flag` property of `id` is then tested. If it’s true, a call to this plug-in is already operating on the object, so it returns. Otherwise, the property is set to true to indicate that a call is in progress on the `id`, as follows:

```
if ( O(id).TT_Flag ) return
else O(id).TT_Flag = true
```

Next, some local variables are set up to hold the text content of `id`, the length of the text, the frequency at which the `DoTextType()` subfunction must be called in order for the typing to take `msecs` milliseconds, a couple of counters and, finally, the repeating interrupts are set up with a call to `setInterval()`, with these statements:

```
var html = html(id)
var len = html.length
var freq = Math.round(msecs / len)
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextType, freq)
```

### The DoTextType() Subfunction

This function starts by assigning the characters so far typed to the local variable `str`. Next, an underline character is placed at the end to simulate a cursor, like this:

```
var str = html.substr(0, ctrl) + '_'
```

After that, the ctrl counter is tested against the value in len. If they match, the text has completed being typed; otherwise, there is more yet to be typed, so ctrl is incremented, like this:

```
if (ctrl++ == len)
{
```

Inside the if() statement, ctrl is reset to 0 ready for the next repeat (if there is one) and ctrl2 is incremented within another if() statement and compared with the value in the number argument. If they match, then all repeats have finished and the TT_Flag property of id is set to false, the repeating interrupts are cancelled with a call to clearInterval(), and the final underline character (which was previously appended to str) is stripped from it using a call to substr(), as follows:

```
ctrl = 0

if (++ctrl2 == number)
{
O(id).TT_Flag = false
clearInterval(iid)
str = str.substr(0, len)
}
```

Next, because different browsers use different properties for the value, if the browser supports the innerText property, it is assigned the value in str; otherwise, the textContent property of id is assigned the value, like this:

```
if (O(id).innerText) O(id).innerText = str
else O(id).textContent = str
```

Then the function returns and, if the repeating interrupts have not been cleared, it will be called up again in another freq milliseconds.

### How To Use It

To use this plug-in, put some text in a container, such as a div or span, and pass that container to the plug-in along with the number of repeats required and the length of time it should take to complete the typing.

Here's a simple example that types out a simple phrase once, over a period of five seconds:

```
<font face='Courier New' size='6'><br>
<div id='text'>The quick brown fox jumps over the lazy dog.</div>
</font>

<script>
window.onload = function()
{
TextType('text', 1, 5000)
}
</script>
```

### The Plug-in

```
function TextType(id, number, msecs)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
TextType(id[j], number, msecs)
return
}

if (O(id).TT_Flag) return
else O(id).TT_Flag = true

var html = html(id)
var len = html.length
var freq = Math.round(msecs / len)
var ctrl = 0
var ctrl2 = 0
var iid = setInterval(DoTextType, freq)

function DoTextType()
{
var str = html.substr(0, ctrl) + '_'
if (ctrl++ == len)
{
ctrl = 0

if (++ctrl2 == number)
{
O(id).TT_Flag = false
clearInterval(iid)
str = str.substr(0, len)
}
}

if (O(id).innerText) O(id).innerText = str
else O(id).textContent = str
}
}
```

## MatrixToText()

This plug-in provides an effect similar to the one used in the *Matrix* movies to make text slowly appear from a random collection of characters. Figure 9-3 shows some text halfway through being revealed using this plug-in.

![](img/faacab81da20861e0f8059a56e67dfa4_295_0.png)

Figure 9-3 This plug-in creates an interesting text reveal effect.

### About the Plug-in

This plug-in takes an object containing some text and replaces it with random characters, then slowly changes them to reveal the original text. It requires the following arguments:

- id An object, object ID, or array of objects and/or object IDs
- msecs The number of milliseconds it should take to reveal the text

| Variable | Description |
| :--- | :--- |
| j | Local variable that iterates through id if it is an array |
| html | Local variable containing the HTML content of id |
| len | Local variable containing the length of html |
| freq | Local variable containing the period in milliseconds between each call to DoMatrixToText() |
| matrix | Local string variable originally containing scrambled text |
| count | Local variable for counting the steps of the transformation |
| chars | Local string variable containing all the upper- and lowercase letters and the digits 0 to 9 |
| iid | Local variable returned from the call to setInterval(), to be used when calling clearInterval() |
| innerText | Property of id in non-Firefox browsers containing the object's text |
| textContent | Property of id in Firefox browsers containing the object's text |
| innerHTML | Property of id containing its HTML |
| INTERVAL | Global variable with the value 30 |
| MT_Flag | Property of id that is true when a call to MatrixToText() is already in progress on it |
