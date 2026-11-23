Executing this code results in the following HTML being shown on the page:

```
<p><b>He</b>/br id="l"/</p>
```

Since the range selection process altered the underlying DOM structure to remain well formed, the resulting DOM structure is well formed even after removing the contents.

extractContents() is similar to deleteContents() in that it also removes the range selection from the document. The difference is that extractContents() returns the range's document fragment as the function value. This allows you to insert the contents somewhere else. Here is an example:

![](bbox=[0.04, 0.29, 0.09, 0.34])

```
var pl = document.getElementById("pl"),
    helloNode = pl.firstChild.firstChild,
    worldNode = pl.lastChild,
    range = document.createRange();

range.setStart(helloNode, 2);
range.setEnd(worldNode, 3);

var fragment = range.extractContents();
pl.parentNode.appendChild(fragment);
```

DOMRangeExample5.htm

In this example, the fragment is extracted and added to the end of the document's <body> element. (Remember, when a document fragment is passed into appendChild(), only the fragment's children are added, not the fragment itself.) The resulting HTML is as follows:

```
<p><b>He</b>/br id="l"/</p>
<b>llo</b>/x wo
```

Another option is to leave the range in place but create a clone of it that can be inserted elsewhere in the document by using cloneContents(), as shown in this example:

```
var pl = document.getElementById("pl"),
    helloNode = pl.firstChild.firstChild,
    worldNode = pl.lastChild,
    range = document.createRange();

range.setStart(helloNode, 2);
range.setEnd(worldNode, 3);

var fragment = range.cloneContents();
pl.parentNode.appendChild(fragment);
```

DOMRangeExample6.htm

This method is very similar to extractContents() because both return a document fragment. The main difference is that the document fragment returned by cloneContents() contains clones of the nodes contained in the range instead of the actual nodes. With this operation, the HTML in the page is as follows: