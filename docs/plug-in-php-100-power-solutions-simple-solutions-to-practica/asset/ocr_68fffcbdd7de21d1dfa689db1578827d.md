# How It Works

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

# The DoResizeTextarea() Subfunction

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

**NOTE** While automatically expanding and reducing the textarea seems to work fine on most major browsers, once the clientHeight property in Firefox has been increased it doesn't seem to reduce it back down again if text is deleted, so the textarea will net shrink. If you can think of a way to get Firefox to reduce as well as increase a textarea according to the text within it, please let me know via the website.