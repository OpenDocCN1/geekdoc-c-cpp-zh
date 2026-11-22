

![](img/faacab81da20861e0f8059a56e67dfa4_86_0.png)

Figure 3-11 Determining the width and height of an object

## About the Plug-ins

These plug-ins return an object's exact width or height, including any margins and borders. They require the following argument:

- id The object whose dimensions are to be returned

### Variables, Arrays, and Functions

| offsetWidth | The object's width |
| offsetHeight | The object's height |
| marginLeft | The object's left margin width |
| marginRight | The object's right border width |
| marginTop | The object's top margin width |
| marginBottom | The object's bottom margin width |
| borderLeft | The object's left border width |
| borderRight | The object's right border width |
| borderTopWidth | The object's top border width |
| borderBottomWidth | The object's bottom border width |
| border | The image object's border property |
| NoPx() | The plug-in to remove 'px' suffixes |

### How They Work

Each function adds together all the properties that affect either an object's width or its height. To return the width of an object, its offsetWidth is added to its marginLeft and marginRight properties, like this:

```
var width = O(id).offsetWidth +
            NoPx(S(id).marginLeft) +
            NoPx(S(id).marginRight)
```

Next, a check is made of its borderLeftWidth and borderRightWidth properties by adding the two values together to obtain their sum. If the result is greater than 0, then that amount is placed in the variable bord. Here is that code section:

```
var bord = NoPx(S(id).borderLeftWidth) +
           NoPx(S(id).borderRightWidth);
```

Next, if an object's border style property overrides an image's border property (even though the border image property retains its value), if bord has a value it is subtracted from the value to be returned. If it doesn't have a value, then the object's image border property value, multiplied by two (once for the left and once for the right border), is subtracted from the value to be returned. This is because the offsetWidth property already includes the widths of any borders, so they are taken off so as to return only the object and its margin's width. Here is the code for this section:

```
if (bord > 0) width -= bord
else if (O(id).border) width -= O(id).border * 2
return width
```

An object's padding width is not returned because none of the plug-ins need to know this value.

To return the height of an object, the same process is used in the H() plug-in, with the properties offsetHeight, marginTop, marginBottom, borderTopWidth, borderBottomWidth, and border.

In either case the calculated value is returned.

> CAUTION If you add together the H() heights of two vertically adjacent boxes (perhaps in order to specify the height of a containing div), if there are margins, the calculated height will be greater than the height the browser actually uses to render both boxes on top of each other, due to vertical margin collapsing, in which only the largest of the two margins is used.

### How To Use Them

To use these plug-ins, pass them the ID of an object whose dimensions you need. Here's some code showing how you might use them:

```
<div id='square'>I'm a square</div>
```

```
<script>
window.onload = function()
{
S('square').width = Px(100)
S('square').height = Px(100)
S('square').backgroundColor = 'yellow'
alert("The object 'square' is " +
W('square') + ' by ' + H('square') + ' pixels.')
}
</script>
```

This example is quite similar to previous ones in that the div called ‘square’ is created in the HTML section. The difference here is that the alert() function displays the width and height of the object using the W() and H() plug-ins.

NOTE You may find it interesting to note the use of all the S(), W(), H() and NoPx() plug-ins here. Already you can see how these plug-ins are coming together to make your programming much easier. Without the earlier functions to build on, these plug-ins might be two or three times the size, but this way they only use a handful of characters, such as W(‘obj’). Once you get a little farther into the book, even more powerful functions will become available to you that would take dozens, if not hundreds, of lines of code to write from scratch.

### The Plug-ins

```
function W(id)
{
   var width  = O(id).offsetWidth +
                NoPx(S(id).marginLeft) +
                NoPx(S(id).marginRight)

   var bord   = NoPx(S(id).borderLeftWidth) +
                NoPx(S(id).borderRightWidth)

   if (bord > 0)   width -= bord
   else if (O(id).border) width -= O(id).border * 2

   return width
}

function H(id)
{
   var height = O(id).offsetHeight +
                NoPx(S(id).marginTop) +
                NoPx(S(id).marginBottom)

   var bord   = NoPx(S(id).borderTopWidth) +
                NoPx(S(id).borderBottomWidth)

   if (bord > 0)   height -= bord
   else if (O(id).border) height -= O(id).border * 2

   return height
}
```

## Html()

Because you will frequently find yourself needing to write to the innerHTML property of objects, I wrote this simple plug-in to keep the code short and improve its readability, as shown in Figure 3-12.

Figure 3-12
This plug-in makes it easy to read and write the HTML contents of an object.

![](img/faacab81da20861e0f8059a56e67dfa4_89_0.png)

### About the Plug-in

This plug-in returns the innerHTML property of the object it is passed. You can use it to either read or write this property. Only the first argument is required to read a value, but both are required to write one:

- id The ID of the object with the innerHTML property to access
- value The value to assign to the innerHTML property

### Variables, Arrays, and Functions

| innerHTML | The property containing the HTML text of an object |

### How It Works

To read a value, the plug-in uses the o() plug-in to reference the object in id and return its innerHTML property. To write a value, you pass a second argument, value, to the plug-in. If the code notices that this argument has been passed, the innerHTML property of id is changed to value. In either case the value of the innerHTML property is returned.

### How To Use It

You can either read or write to the innerHTML property of an object that supports it using this function. To write to it you use a statement such as this:

```
Html('mydiv', 'This is some new text')
```

To read from the property, you use a statement such as this:

```
var contents = Html('mydiv')
```

Here's some code that uses a couple of alert() calls so you can see the before and after effects of using the plug-in:

```
<div id='heading'><h1>This is a heading</h1></div>
```

```
<script>
window.onload = function()
{
    alert(Html('heading'))
    Html('heading', '<h2>This is a subheading</h2>')
    alert(Html('heading'))
}
</script>
```

The first section of HTML creates a div with an <h1> heading. Then the <script> section immediately pops up an alert showing this value by using a call to Html(). After that, the value of the object's innerHTML property is changed to a subheading, again using Html(), and then a second call to the JavaScript alert() function redisplay the property, using the Html() function—at which time you will see that the contents has changed.

### The Plug-in

```
function Html(id, value)
{
    if (typeof value == UNDEF)
        O(id).innerHTML = value
    return O(id).innerHTML
}
```

## SaveState()

After you change the properties for an object, there are times when you might want to restore it to its original state. This plug-in allows you to back up all the most important style properties of an object. Figure 3-13 shows a div being prepared with a few values prior to testing the SaveState() plug-in.

### About the Plug-in

This plug-in backs up several of the most important style properties of an object, where they can be later retrieved should you need them. It takes the following argument:

- id The object whose properties are to be backed up

Figure 3-13 Creating a div with which to test saving and restoring states

![](img/faacab81da20861e0f8059a56e67dfa4_90_0.png)

