
## DOM Objects

| Property | Type | Description |
|---|---|---|
| appendChild(node) | function | places given node at the end of this node's child list |
| checked | boolean | Whether a checkbox or radio button is checked |
| childNodes | array | an array of all this node's children |
| className | string | The class attribute of the element ("" if no class is set) |
| disabled | boolean | Whether a form control is disabled |
| firstChild, lastChild | DOM node | start/end of this node's list of children |
| href | string | Target URL for a link (a) |
| id | string | The id attribute of the element (undefined if no id is set) |
| innerHTML | string | The HTML markup and content inside the element, i.e., between its opening and closing tags ("" if there is no content) |
| insertBefore(new, old) | function | places given new node in this node's child list just before old |
| parentNode | DOM node | the element that contains this node |
| previousSibling, nextSibling | DOM node | neighboring nodes that have the same parent |
| removeChild(node) | function | removes given node from this node's child list |
| replaceChild(new, old) | function | replaces given child with new node |
| src | string | Source URL for an image (img) |
| style | object | An object representing the element's style attributes |
| tagName | string | The element's HTML tag, in uppercase (such as "DIV") |
| textContent | string | The text (without HTML tags) inside a node |
| value | string | Text inside a form control such as an input or textarea |

## window Object

| Property | Description |
| :--- | :--- |
| alert("message") | shows "message" to user in a pop-up dialog box |
| blur(), focus() | bringing a window to the foreground or background |
| confirm("message") | confirms a user's decision with a Yes/No or OK/Cancel box |
| open(URL, name, options) close() | popping up new browser windows |
| moveBy(dx, dy) moveTo(x, y) | move browser window to an (x, y) position on the screen |
| print() | sending a web page to the printer |
| prompt("message") | prompts the user for a value in a pop-up box |
| resizeBy(dw, dh) resizeTo(width, height) | resizing the browser window |
| scrollBy(dx, dy) scrollTo(x, y) | scrolling up and down the page to a particular point |
| setInterval(f, delayMS), setTimeout(f, delayMS), clearInterval(timerID), clearTimeout(timerID) | timers (see Events chapter) |

## document Object

| Property/Method Name | Type | Description |
| :--- | :--- | :--- |
| body | DOM element | the DOM object for the page's body |
| cookie | string | a string representation of all "cookies" (client-side data) supplied to this page |
| getElementsById(id) | function | returns DOM element with given id attribute |
| getElementsByTagName(tag) | function | returns an array of DOM elements with the given HTML element, such as "div" |
| getElementsByName(name) | function | returns array of DOM elements with given name attribute |
| querySelector(sel), querySelectorAll(sel) | function | returns the first element (or all elements, respectively) that match the given CSS-style selector string |
| referrer | string | URL of document user viewed before this one |
| title | string | title of the web page as shown in title bar |
| URL | string | complete URL of this web page |

## Events

| Event Name | Occurs When... |
| :--- | :--- |
| abort | the user cancels the loading of the page |
| blur | this element loses keyboard focus |
| change | the value of a control (e.g., select box) changes |
| click | an object is clicked (mouse is pressed then released) |
| contextmenu | the user right-clicks to pop up a context menu |
| dblclick | an object is double-clicked (two rapid clicks in a row) |
| focus | this element gains keyboard focus |
| keydown | a user presses a key while this element has keyboard focus |
| keypress | a user presses and releases a key while this element has keyboard focus (not well standardized across browsers) |
| keyup | a user releases a key while this element has keyboard focus |
| load | the page has finished loading |
| mousedown | a mouse button is pressed |
| mousemove | the mouse cursor moves within this element |
| mouseout | the mouse cursor exits this element |
| mouseover | the mouse cursor enters this element |
| mouseup | a mouse button is released |
| reset | the form is being reset |
| select | the user selects text in an element |
| submit | the form is being submitted |
| unload | the user chooses to leave the page |

## JSON Functions

| Function Name | Description |
| :--- | :--- |
| JSON.parse(text) | converts the given string of JSON data into an equivalent JavaScript object and returns that object |
| JSON.stringify(object) | converts a JavaScript object into a string of JSON data; the complement of JSON.parse |

## Ajax XMLHttpRequest Object

| Property/Method Name | Behavior |
|---|---|
| abort() | halts a web request in progress |
| onreadystatechange | an event that fires when the web request's state changes |
| open(method, url, async) | begins a web request |
| readyState | the current state of the web request |
| responseJSON | a JSON object representing the data that has been fetched |
| responseText | a string representing the data that has been fetched |
| responseXML | XML data that has been fetched, as a DOM Document |
| send(data) | called after open to complete a web request |
| status | HTTP status code sent back by the web server |
| statusText | the text sent back by the web server about its status |

## SQL

### Querying Data

```
SELECT [DISTINCT] column1, column2, ..., columnN
FROM table
WHERE predicate(s)
```

### Inserting / Updating / Deleting Values

```
INSERT INTO table [(column1, column2, ..., columnN)]
VALUES (value1, value2, ..., valueN)
```

```
UPDATE table SET column1 = value1, column2 = value2, ..., columnN = valueN
WHERE predicate(s)
```

```
DELETE FROM table WHERE condition(s)
```

### Multi-Table Query (Join)

```
SELECT column(s) FROM table1
JOIN table2 ON condition(s)
JOIN tableN ON condition(s)
WHERE condition(s);
```

### Metadata About Databases and Tables

```
SHOW DATABASES;
USE database;
SHOW TABLES;
DESCRIBE table;
```

## Index

- $ function ........................ 384, 394
- $$ function
  - misusing ...................... 367
- .com .............................. 8
- AAC ............................... 43
- absolute position ................. 126
- absolute URL ...................... 23
- accessibility ..................... 268
  - checklist ..................... 270
- Adventure Recommender
  - final version ................. 534
  - security of ................... 607
- Ajax .............................. 442
  - asynchronous .................. 448
  - errors ........................ 447, 454
  - history ....................... 444
  - responseText property ......... 445
  - responseXML property .......... 461
  - security ...................... 582
  - security and debugging ........ 456
  - synchronous requests .......... 445
  - with Prototype ................ 451
- Ajax.InPlaceEditor ................ 407
- Ajax.Request ...................... 452
  - options ....................... 452
- alert function .................... 279
  - for debugging ................. 293
- alignment ......................... 64, 123
  - design ........................ 259
- Amazing Adder ..................... 297
- Amazing Multiplier ................ 288
- anchor ............................ 8, 25
- Animal Game
  - final version ................. 486
- anonymous function ................ 343
- Apache ............................ 7
- ARPANET ........................... 2
- array
  - associative ................... 233, 384, 526
- JavaScript ........................ 284, 314
- PHP ............................... 155, 164, 181
- ASP.NET ........................... 11
  - asynchronous communication .... 443
  - attribute ..................... 22
  - attribute selector ............ 223
  - audio ......................... 41
  - autocomplete
    - attribute ................. 211
    - Autocompleter.Local ....... 406
    - Scriptaculous ............. 406
- Autocompleter.Local ............... 406
- Berners-Lee, Tim .................. 2
- blink tag ......................... 65
- border ............................ 100
  - collapsed ..................... 102
  - properties .................... 101
  - radius ........................ 102
- box model ......................... 100
- breadcrumb ........................ 264, 265
- Butler, Eric ...................... 616
- button ............................ 278
- Camp, Amanda ...................... 466
- Cartesian product (database query) ... 509
- cascading style sheets ............ See CSS
- centering block elements .......... 122
- CERN .............................. 2
- character entity reference ........ 37
- character set ..................... 46
- checkbox .......................... 213
  - vs. radio button/menu ......... 219
- Chrome (browser)
  - cookies ....................... 544
- Chrome (web browser) .............. 7
- class selector .................... 73
- clear property .................... 112
- client code ....................... 190
- client-side scripting ............. 276
- code injection .................... 585
- color
  - proper usage .................. 256
