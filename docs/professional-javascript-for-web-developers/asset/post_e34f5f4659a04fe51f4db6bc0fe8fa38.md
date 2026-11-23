
of code using the text-node technique. If you need to do this in an earlier Safari version, the following code can be used:

```
var script = document.createElement("script");
script.type = "text/javascript";
var code = "function sayHi() { alert('hi'); }";
try {
    script.appendChild(document.createTextNode("code"));
} catch (ex) {
    script.text = "code";
}
document.body.appendChild(script);
```

Here, the standard DOM text-node method is attempted first, because it works in everything but Internet Explorer, which will throw an error. If that line causes an error, that means it is Internet Explorer, and the text property must be used. This can be generalized into the following function:

![](img/aa3758c8bb399783ef1ddf650540c2c3_389_0.png)

```
function loadScriptString(code) {
    var script = document.createElement("script");
    script.type = "text/javascript";
    try {
        script.appendChild(document.createTextNode(code));
    } catch (ex) {
        script.text = code;
    }
    document.body.appendChild(script);
}
```

The function is called as follows:

```
loadScriptString("function sayHi() { alert('hi'); }");
```

DynamicScriptExample02.htm

Code loaded in this manner is executed in the global scope and is available immediately after the script finishes executing. This is essentially the same as passing the string into eval() in the global scope.

## Dynamic Styles

CSS styles are included in HTML pages using one of two elements. The <link> element is used to include CSS from an external file, whereas the <style> element is used to specify inline styles. Similar to dynamic scripts, dynamic styles don't exist on the page when it is loaded initially; rather, they are added after the page has been loaded.

Consider this typical <link> element:

```
<link rel="stylesheet" type="text/css" href="styles.css">
```

This element can just as easily be created using the following DOM code:

```
var link = document.createElement("link");
link.rel = "stylesheet";
link.type = "text/css";
link.href = "styles.css";
var head = document.getElementsByTagName("head")[0];
head.appendChild(link);
```

This code works in all major browsers without any issue. Note that <link> elements should be added to the <head> instead of the body for this to work properly in all browsers. The technique can be generalized into the following function:

```
function loadStyles(url){
    var link = document.createElement("link");
    link.rel = "stylesheet";
    link.type = "text/css";
    link.href = url;
    var head = document.getElementsByTagName("head")[0];
    head.appendChild(link);
}
```

The loadStyles() function can then be called like this:

```
loadStyles("styles.css");
```

Loading styles via an external file is asynchronous, so the styles will lay out of order with the JavaScript code being executed. Typically it's not necessary to know when the styles have been fully loaded; however, there are some techniques (events, discussed in Chapter 13) that can be used to accomplish this.

The other way to define styles is using the <style> element and including inline CSS, such as this:

```
<style type="text/css">
    body {
        background-color: red;
    }
</style>
```

Logically, the following DOM code should work:

```
var style = document.createElement("style");
style.type = "text/css";
style.appendChild(document.createTextNode("body{background-color:red;}"));
var head = document.getElementsByTagName("head")[0];
head.appendChild(style);
```

![](img/aa3758c8bb399783ef1ddf650540c2c3_390_0.png)

This code works in Firefox, Safari, Chrome, and Opera but not in Internet Explorer. Internet Explorer treats <style> nodes as special, similar to <script> nodes, so you won't allow access to its child nodes. In fact, Internet Explorer throws the same error as when you try to add a child node to a <script> element. The workaround for Internet Explorer is to access the element's styleSheet property, which in turn has a property called cssText that may be set to CSS code (both of these properties are discussed further in Chapter 12), as this code sample shows:

```
var style = document.createElement("style");
style.type = "text/css";
try{
  style.appendChild(document.createTextNode("body{background-color:red;}"));
} catch (ex){
  style.styleSheet.cssText = "body{background-color:red;}";
}
var head = document.getElementsByTagName("head")[0];
head.appendChild(style);
```

Similar to the code for adding inline scripts dynamically, this new code uses a try-catch statement to catch the error that Internet Explorer throws and then responds by using the Internet Explorer–specific way of setting styles. The generic solution is as follows:

![](img/aa3758c8bb399783ef1ddf650540c2c3_391_0.png)

```
function loadStyleString(css) {
  var style = document.createElement("style");
  style.type = "text/css";
  try{
    style.appendChild(document.createTextNode(css));
  } catch (ex){
    style.styleSheet.cssText = css;
  }
  var head = document.getElementsByTagName("head")[0];
  head.appendChild(style);
}
```

DynamicStyleExample02.htm

The function can be called as follows:

```
loadStyleString("body{background-color:red;}");
```

Styles specified in this way are added to the page instantly, so changes should be seen immediately.

> If you're coding for Internet Explorer specifically, be careful using styleSheet.cssText. If you reuse the same <style> element and try to set this property more than once, it has a tendency to crash the browser. Also, setting cssText to the empty string has the potential to crash the browser as well. This is a bug in the browser that hopefully will be fixed in the future.

## Manipulating Tables

One of the most complex structures in HTML is the <table> element. Creating new tables typically means numerous tags for table rows, table cells, table headers, and so forth. Because of this complexity, using the core DOM methods to create and change tables can require a large amount of code. Suppose you want to create the following HTML table using the DOM:

```
<table border="1" width="100%">
<tbody>
<tr>
<td>Cell 1,1</td>
<td>Cell 2,1</td>
</tr>
<tr>
<td>Cell 1,2</td>
<td>Cell 2,2</td>
</tr>
</tbody>
</table>
```

To accomplish this with the core DOM methods, the code would look something like this:

```
//create the table
var table = document.createElement("table");
table.border = 1;
table.width = "100%";

//create the tbody
var tbody = document.createElement("tbody");
table.appendChild(tbody);

//create the first row
var row = document.createElement("tr");
tbody.appendChild(row);
var cell1_1 = document.createElement("td");
cell1_1.appendChild(document.createTextNode("Cell 1,1"));
row.appendChild(cell1_1);
var cell1_2 = document.createElement("td");
cell1_2.appendChild(document.createTextNode("Cell 2,1"));
row.appendChild(cell1_2);

//create the second row
var row2 = document.createElement("tr");
tbody.appendChild(row2);
var cell2_2 = document.createElement("td");
cell2_2.appendChild(document.createTextNode("Cell 1,2"));
row2.appendChild(cell2_2);
var cell2_2 = document.createElement("td");
cell2_2.appendChild(document.createTextNode("Cell 2,2"));
row2.appendChild(cell2_2);

//add the table to the document body
document.body.appendChild(table);
```

This code is quite verbose and a little hard to follow. To facilitate building tables, the HTML DOM adds several properties and methods to the <table>, <tbody>, and <tr> elements.

The `<table>` element adds the following:

- caption — Pointer to the `<caption>` element (if it exists).
- tBodies — An HTMLCollection of `<tbody>` elements.
- tFoot — Pointer to the `<tfoot>` element (if it exists).
- tHead — Pointer to the `<thead>` element (if it exists).
- rows — An HTMLCollection of all rows in the table.
- createTHead() — Creates a `<thead>` element, places it into the table, and returns a reference.
- createTFoot() — Creates a `<tfoot>` element, places it into the table, and returns a reference.
- createCaption() — Creates a `<caption>` element, places it into the table, and returns a reference.
- deleteTHead() — Deletes the `<thead>` element.
- deleteTFoot() — Deletes the `<tfoot>` element.
- deleteCaption() — Deletes the `<caption>` element.
- deleteRow(pos) — Deletes the row in the given position.
- insertRow(pos) — Inserts a row in the given position in the rows collection.

The `<tbody>` element adds the following:

- rows — An HTMLCollection of rows in the `<tbody>` element.
- deleteRow(pos) — Deletes the row in the given position.
- insertRow(pos) — Inserts a row in the given position in the rows collection and returns a reference to the new row.

The `<tr>` element adds the following:

- cells — An HTMLCollection of cells in the `<tr>` element.
- deleteCell(pos) — Deletes the cell in the given position.
- insertCell(pos) — Inserts a cell in the given position in the cells collection and returns a reference to the new cell.

These properties and methods can greatly reduce the amount of code necessary to create a table. For example, the previous code can be rewritten using these methods as follows (the highlighted code is updated):

```
//create the table
var table = document.createElement("table");
table.border = 1;
table.width = "100%";

//create the tbody
var tbody = document.createElement("tbody");
```
