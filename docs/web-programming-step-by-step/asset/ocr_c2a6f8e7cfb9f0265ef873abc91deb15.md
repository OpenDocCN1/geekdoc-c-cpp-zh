actually properties inside the window object, and you can optionally refer to them by their full names such as window.location or window.history. All of the code and variables you write in your JavaScript program become part of the window object.

| Method Name(s) | Description |
|---|---|
| alert, confirm, prompt | popup boxes (see JavaScript chapter) |
| setInterval, setTimeout, clearInterval, clearTimeout | timers (see Events chapter) |
| open(URL, name, options) close() | popping up new browser windows |
| print() | sending a web page to the printer |
| blur(), focus() | bringing a window to the foreground or background |
| moveBy(dx, dy) moveTo(x, y) | move browser window to an (x, y) position on the screen |
| resizeBy(dw, dh) resizeTo(width, height) | resizing the browser window |
| scrollBy(dx, dy) scrollTo(x, y) | scrolling up and down the page to a particular point |

Table 9.2 Methods of the window object

The document object represents the current web page and is the top-level object for all HTML elements on the current web page. We have already interacted with the document object by calling its getElementById method to access objects on our web page. Table 9.3 lists some useful properties of this object. The document object also contains some array like properties such as forms[] and images[] and some methods such as open(), close(), and writeln(), but it is generally considered poor style to use these features, so they are not listed here.

| Property Name | Type | Description |
|---|---|---|
| body | DOM element | the DOM object for the page's body |
| cookie | string | a string representation of all "cookies" (client-side data) supplied to this page |
| referrer | string | the URL of the document the user was viewing before this one |
| title | string | title of the web page as shown in title bar |
| URL | string | complete URL of this web page |

Table 9.3 Properties of the document object

The properties in the document object can be quite useful. For example, the document.body property provides direct access to the DOM object for the page's <body> tag and can be used to set a style on the entire page body or add/remove content directly from the body of the page. Later in this