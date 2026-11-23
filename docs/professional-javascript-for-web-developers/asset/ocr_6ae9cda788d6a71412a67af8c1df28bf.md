end point is changed using setEndBefore(), making the end point of range1 come after the end point of range2 (see Figure 12-10), so the method returns 1.

![](bbox=[0.54, 0.1, 0.9, 0.19])

# Cloning DOM Ranges

Ranges can be cloned by calling the cloneRange() method. This method creates an exact duplicate of the range on which it is called:

```
var newRange = range.cloneRange();
```

The new range contains all of the same properties as the original, and its end points can be modified without affecting the original in any way.

# Clean Up

When you are done using a range, it is best to call the detach() method, which detaches the range from the document on which it was created. After calling detach(), the range can be safely dereferenced, so the memory can be reclaimed through garbage collection. Here is an example:

```
range.detach(); //detach from document
range = null; //dereferenced
```

Following these two steps is the most appropriate way to finish using a range. Once it is detached, a range can no longer be used.

# Ranges in Internet Explorer 8 and Earlier

While Internet Explorer 9 supports DOM ranges, versions 8 and earlier do not. Earlier versions do, however, support a similar concept called text ranges. Text ranges are proprietary to Internet Explorer and so have not been implemented in any other browsers. This type of range deals specifically with text (not necessarily DOM nodes). The createTextRange() method can be called on a small number of elements: <body>, <button>, <input>, and <textarea>. Here is an example:

```
var range = document.body.createTextRange();
```

Creating a range in this way allows it to be used anywhere on the page (whereas creating a range on one of the other specified elements limits the range to working on that element). As with DOM ranges, there are a number of ways to use Internet Explorer text ranges.

# Simple Selection in Internet Explorer Ranges

The simplest way to select an area of the page is to use a range's findText() method. This method finds the first instance of a given text string and moves the range to surround it. If the text isn't found, the method returns false; otherwise, it returns true. Once again, consider the following HTML code:

```
<p id="p1"><b>Hello</b> world!</p>
```