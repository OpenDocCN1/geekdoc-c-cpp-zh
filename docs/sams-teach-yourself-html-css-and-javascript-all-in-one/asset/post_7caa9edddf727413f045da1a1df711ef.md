
Figure 15.2 shows the output of Listing 15.1.

![](img/dc3540d1870e97001a88e6a215b15714_310_0.png)

FIGURE 15.2 Viewing the last modified date of a document.

> NOTE You might find that the document.lastModified property doesn't work on your web pages or returns the wrong value. The date is received from the web server, and some servers do not maintain modification dates correctly.

If you use JavaScript to display the value of this document property, you don't have to remember to update the date each time you modify the page, should you choose to expose this information to the user. (You could also use the script to always print the current date instead of the last modified date, but that would be cheating.)

## Writing Text in a Document

The simplest document object methods are also the ones you will use most often. In fact, you've used one of them already even in the most basic examples in this book so far. The document.write method prints text as part of the HTML in a document window. An alternative statement, document.writeln, also prints text, but it also includes a newline (\n) character at the end. This is handy when you want your text to be the last thing on the line.

> CAUTION Bear in mind that the newline character is displayed as a space by the browser, except inside a <pre> container. You will need to use the <br/> tag if you want an actual line break.

You can use these methods only within the body of the web page, so they will be executed when the page loads. You can't use these methods to add to a page that has already loaded without reloading it. You can write new content for a document, however, as the next section explains.

> NOTE You can also directly modify the text on a web page by using more advanced features of the DOM, which you'll learn about later in this chapter.

The document.write method can be used within a <script> tag in the body of an HTML document. You can also use it in a function, provided you include a call to the function within the body of the document, as you saw in Listing 15.1.

## Using Links and Anchors

Another child of the document object is the link object. Actually, there can be multiple link objects in a document. Each one includes information about a link to another location or an anchor.

You can access link objects with the links array. Each member of the array is one of the link objects in the current page. A property of the array, document.links.length, indicates the number of links in the page.

Each link object (or member of the links array) has a list of properties defining the URL. The href property contains the entire URL, and other properties define portions of it. These are the same properties as the location object, defined later in this chapter.

You can refer to a property by indicating the link number and property name. For example, the following statement assigns the entire URL of the first link to the variable link1:

```
link1 = links[0].href;
```

The anchor objects are also children of the document object. Each anchor object represents an anchor in the current document—a particular location that can be jumped to directly.

Like links, you can access anchors with an array: anchors. Each element of this array is an anchor object. The document.anchors.length property gives you the number of elements in the anchors array.

## Accessing Browser History

The history object is another child (property) of the window object. This object holds information about the URLs that have been visited before and after the current one, and it includes methods to go to previous or next locations.

The history object has one property you can access:

- history.length keeps track of the length of the history list—in other words, the number of different locations that the user has visited.

The history object has three methods you can use to move through the history list:

> NOTE The history object has current, previous, and next properties that store URLs of documents in the history list. However, for security and privacy reasons, these objects are not normally accessible by browsers.

- history.go() opens a URL from the history list. To use this method, specify a positive or negative number in parentheses. For example, history.go(-2) is equivalent to pressing the Back button twice.

- history.back() loads the previous URL in the history list—equivalent to pressing the Back button.

- history.forward() loads the next URL in the history list, if available. This is equivalent to pressing the Forward button.

You can use the back and forward methods of the history object to add your own Back and Forward buttons to a web document. The browser already has Back and Forward buttons, of course, but it’s occasionally useful to include your own links that serve the same purpose.

Suppose you wanted to create a script that displays Back and Forward buttons and use these methods to navigate the browser. Here’s the code that will create the Back button:

```
<input type="button" onclick="history.back();" value="Go Back">
```

The <input> tag defines a button labeled Go Back. The onclick event handler uses the history.back() method to go to the previous in history. The code for the Go Forward button is similar:

```
<input type="button" onclick="history.forward();" value="Go Forward">
```

With these out of the way, you just need to build the rest of the HTML document. Listing 15.2 shows a complete HTML document, and Figure 15.3 shows a browser’s display of the document. After you load this document into a browser, visit other URLs and make sure the Back and Forward buttons work as expected.

## LISTING 15.2 A Web Page That Uses JavaScript to Include Back and Forward Buttons

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Using Back and Forward Buttons</title>
</head>
<body>
<h1>Using Back and Forward Buttons</h1>
<p>This page allows you to go back or forward to pages in
the history list. These should be equivalent to the back
```

## LISTING 15.2 Continued

```
<p>and forward button in the browser's toolbar.</p>
<p>
<input type="button"
onclick="history.back();"
value="Go Back" />
<input type="button"
onclick="history.forward();"
value="Go Forward" />
</p>
</body>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_313_0.png)

## FIGURE 15.3 Showing custom Back and Forward buttons.

## Working with the location Object

A third child of the window object is the location object. This object stores information about the current URL stored in the window. For example, the following statement loads a URL into the current window: window.location.href="http://www.google.com";

The href property used in this statement contains the entire URL of the window's current location. You can also access portions of the URL with various properties of the location object. To explain these properties, consider the following URL:

http://www.google.com:80/search?q=javascript

The following properties represent parts of the URL:

- location.protocol is the protocol part of the URL (http: in the example).
- location.hostname is the host name of the URL (www.google.com in the example).
- location.port is the port number of the URL (80 in the example).
- location.pathname is the filename part of the URL (search in the example).
- location.search is the query portion of the URL, if any (q=javascript in the example).

> **CAUTION**
> 
> Although the location.href property usually contains the same URL as the document.URL property described earlier in this chapter, you can't change the document.URL property. Always use location.href to load a new page.

Unused in this example but also accessible are

- location.host is the hostname of the URL plus the port number.
- location.hash is the anchor name used in the URL, if any (#anchor in the example).

The link object, introduced earlier this chapter, also includes this list of properties for accessing portions of the URL.

The location object has three methods:

- location.assign() loads a new document when used as follows: location.assign('http://www.google.com')
- location.reload() reloads the current document. This is the same as the Reload button on the browser's toolbar. If you optionally include the true parameter, it will ignore the browser's cache and force a reload whether the document has changed or not.
- location.replace() replaces the current location with a new one. This is similar to setting the location object's properties yourself. The difference is that the replace method does not affect the browser's history. In other words, the Back button can't be used to go to the previous location. This is useful for splash screens or temporary pages that it would be useless to return to.

## More About the DOM Structure

Previously in this chapter, you learned how some of the most important DOM objects are organized: The window object contains the document
