Figure 3-12
This plug-in makes it easy to read and write the HTML contents of an object.

![](bbox=[0.295, 0.115, 0.85, 0.305])

# About the Plug-in

This plug-in returns the innerHTML property of the object it is passed. You can use it to either read or write this property. Only the first argument is required to read a value, but both are required to write one:

+   - id The ID of the object with the innerHTML property to access
+   - value The value to assign to the innerHTML property

# Variables, Arrays, and Functions

| innerHTML | The property containing the HTML text of an object |

# How It Works

To read a value, the plug-in uses the o() plug-in to reference the object in id and return its innerHTML property. To write a value, you pass a second argument, value, to the plug-in. If the code notices that this argument has been passed, the innerHTML property of id is changed to value. In either case the value of the innerHTML property is returned.

# How To Use It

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
```