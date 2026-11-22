

```
function FP_Off()
{
    if (O(id).value == prompt)
    {
    O(id).FP_Empty = true
    O(id).value = ''
    S(id).fontStyle = ''
    S(id).color = inputcolor
    }
    else O(id).FP_Empty = false
    }
```

```
function FP_On()
{
    if (O(id).value == '' || O(id).value == prompt)
    {
    O(id).FP_Empty = true
    O(id).value = prompt
    S(id).fontStyle = promptstyle
    S(id).color = promptcolor
    }
    else O(id).FP_Empty = false
    }
```

## ResizeTextarea()

When you offer a textarea field in a form in which users can enter more than a single line of input, it can be difficult to decide how large to make it. If it is too small, users will have to scroll back and forth through it when making revisions. On the other hand, if it is too large, it wastes space and can look intimidating, implying that a large amount of text is expected to be input.

This plug-in provides the solution by allowing you to specify minimum and maximum vertical heights within which the textarea is allowed to expand or contract, according to the amount of text entered. In Figure 12-2, a 64 by 3 column textarea is displayed, in which some text is being entered.

Then, in Figure 12-3, a total of 8 lines of text have been input, and the textarea has expanded accordingly.

### About the Plug-in

This plug-in adjusts the height of a textarea field according to the amount of text it contains, within bounds that you specify. It requires the following arguments:

- id An object or object ID or an array of objects and/or object IDs
- min Optional argument specifying the minimum height that id can be reduced to
- max Optional argument specifying the maximum height that id can be enlarged to

Figure 12-2
Some text is being entered into a textarea form field.

![](img/faacab81da20861e0f8059a56e67dfa4_373_0.png)

### Variables, Arrays, and Functions

| j | Local variable for iterating through id if it is an array |
|---|---|
| onmouseup | Event of id that calls the subfunction after a mouse click |
| onkeyup | Event of id that calls the subfunction after a key press |
| scrollHeight | Property of id containing its total height in pixels |
| clientHeight | Property of id containing its visible height pixels |
| rows | Property of id containing its number of rows |
| DoResizeTextarea() | Subfunction to resize the height of id |

Figure 12-3
After several more lines are entered, the textarea expands accordingly.

![](img/faacab81da20861e0f8059a56e67dfa4_373_1.png)

### How It Works

This plug-in starts by calling itself recursively if id is an array, passing each element to be processed individually, like this:

```
if (id instanceof Array)
{
    for (var j = 0 ; j < id.length ; ++j)
        ResizeTextarea(id[j], min, max)
        return
}
```

Next, if min or max have not been passed values, they are assigned defaults of 0 and 100 lines, respectively:

```
min = min ? min : 0
max = max ? max : 100
```

Finally, in the setup section, the onmouseup and onkeyup events of id are assigned to the DoResizeTextarea() subfunction:

```
O(id).onmouseup = DoResizeTextarea
O(id).onkeyup = DoResizeTextarea
```

### The DoResizeTextarea() Subfunction

This function contains just two while () loops. The first one continuously increases the number of rows that id has until either the text in the textarea is fully visible, or the maximum number of rows in the argument max is reached:

```
while (O(id).scrollHeight > O(id).clientHeight && O(id).rows < max)
    ++O(id).rows
```

The second while () loop performs the inverse, reducing the height of the textarea so that it is only as large as the text it contains or until it reaches the minimum height supplied in the argument min:

```
while (O(id).scrollHeight < O(id).clientHeight && O(id).rows > min)
    --O(id).rows
```

**NOTE** While automatically expanding and reducing the textarea seems to work fine on most major browsers, once the clientHeight property in Firefox has been increased it doesn't seem to reduce it back down again if text is deleted, so the textarea will not shrink. If you can think of a way to get Firefox to reduce as well as increase a textarea according to the text within it, please let me know via the website.

### How To Use It

To use this plug-in, prepare the textarea by setting it to the width and height you need, then pass it to the plug-in, along with an optional minimum and maximum height. This example shows how:

```
<h3>Please enter a short bio</h3>
<textarea id='ta' rows='3' cols='64'></textarea>

<script>
window.onload = function()
{
    ResizeTextarea('ta', 3, 8)
}
</script>
```

In this example, a minimum height of 3 and a maximum height of 8 rows have been passed. However, you can omit one or both of these arguments, in which case minimum and maximum values of 0 and 10 will be used.

### The Plug-in

```
function ResizeTextarea(id, min, max)
{
    if (id instanceof Array)
    {
        for (var j = 0 ; j < id.length ; ++j)
            ResizeTextarea(id[j], min, max)
    }
    return

    min = min ? min : 0
    max = max ? max : 10

    O(id).onmouseup = DoResizeTextarea
    O(id).onkeyup = DoResizeTextarea

    function DoResizeTextarea()
    {
        while (O(id).scrollHeight > O(id).clientHeight && O(id).rows < max)
            ++O(id).rows

        while (O(id).scrollHeight < O(id).clientHeight && O(id).rows > min)
            --O(id).rows
    }
}
```

## ValidateEmail()

With this plug-in, you can make a quick test on a supplied e-mail address to determine whether it is legally structured. This lets you filter out typos, as well as people simply entering nonsense to see what will happen. Figure 12-4 shows the result of testing the fictitious e-mail address bill@gates.com, which validates since it is correctly formed.

Figure 12-4
This plug-in tests whether an e-mail address validates.

![](img/faacab81da20861e0f8059a56e67dfa4_376_0.png)

### About the Plug-in

This plug-in checks whether an e-mail address is correctly structured and in a valid format. It requires the following argument:

- email A string containing the e-mail address to validate

### Variables, Arrays, and Functions

| Variable | Description |
| :--- | :--- |
| at | Local variable containing the position of the @ sign in email |
| left | Local variable containing the part of email before the @ |
| right | Local variable containing the part of email after the @ |
| ilen | Local variable containing the length of left |
| rlen | Local variable containing the length of right |
| test() | Function to test for a match in a string |
| indexOf() | Function to locate the first occurrence of one string in another |

### How It Works

This function tests various aspects of a supplied string to check whether it conforms to the correct standards for an e-mail address. It starts off by seeing if there is an @ symbol in the string, using a call to indexOf():

```
var at = email.indexOf('@')
```

Then, if there is no @ or the argument contains characters that are not word characters (a-z, A-Z, 0-9), hyphens, periods, or the _, underscore, or plus symbols, the plug-in returns false, as it has already been determined that the e-mail address is invalid, as follows:

```
if (at == -1 || /[^\w\-\.\_\\+]/.test(email)) return false
```

Next, the variables left and right are assigned the string on either side of the @ symbol, and the variables ilen and rlen are then set to the lengths of each, like this:

```
var left = email.substr(0, at)
var right = email.substr(at + 1)
var ilen = left.length
var rlen = right.length
```

Using these values, if left is less than 1 or greater than 64 characters, or right is less than 4 or greater than 254 characters, or if there is no period after the @ symbol, then e-mail address is invalid, and so the plug-in returns false:

```
if (ilen < 1 || ilen > 64 || rlen < 4 || rlen > 254 ||
right.indexOf('.') == -1) return false
```

After all these tests, the format of the e-mail address appears to be valid, so the value
is returned:

```
return true
```

**NOTE** A valid e-mail address should be of the form 1-64 characters@4-255 characters. It can
contain the letters a-z or A-Z, the digits 0-9, and the hyphen, period, underline and plus
characters. No other characters are recommended, even though some may seem to be supported,
as they could conflict with shell scripts or other programs used to process e-mails. If you need to
support other characters place them into the regular expression passed to the test() function in
the second line of the plug-in. Also there should always be a period after the @ symbol to divide
the domain name from the top level domain extension.

### How To Use It

To use this plug-in, pass it a string containing an e-mail address, and it will return either
true or false, depending on whether the e-mail address is valid. Here's an example that
will let you test the plug-in by entering different e-mail addresses:

```
Email: <input id='email' type='text' name='email' />
<button id='button'>Submit</button>
<script>
window.onload = function()
{
    O('button').onclick = function()
    {
        if (ValidateEmail(O('email').value)) alert("That address is valid")
        else alert("That email address is invalid")
    }
}
</script>
```

The HTML section creates an input field and then places a button after it. The <script>
section then attaches an anonymous, inline function to the button via its onclick event,
which validates the e-mail address each time it is clicked.

### The Plug-in

```
function ValidateEmail(email)
{
    var at = email.indexOf('@')
```

