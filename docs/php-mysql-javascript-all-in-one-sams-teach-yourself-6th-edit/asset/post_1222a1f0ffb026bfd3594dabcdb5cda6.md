
<title>AJAX Live Search Example</title>
<script type="text/javascript" src="ajax.js"></script>
</head>
<body>
<h1>AJAX Live Search Example</h1>
<p><strong>Search for:</strong></p>
<input type="text" size="40" id="searchlive"/>
<div id="results">
    <ul id="list">
        <li>Search results will display here.</li>
    </ul>
</div>
<script type="text/javascript" src="search.js"></script>
</body>
</html>

This HTML document includes the following:

- The `<script>` tag in the `<head>` section includes the AJAX library, ajax.js.
- The `<script>` tag in the `<body>` section includes the search.js script, which you'll create next.
- The `<input>` element with the id value "searchlive" is where you'll type your search query.
- The `<div>` element with the id value "results" acts as a container for the dynamically fetched results. A bulleted list is created with a `<ul>` tag; this will be replaced with a list of results when you start typing.

## The PHP Back End

Next, you'll need a server-side program to produce the search results. This PHP program includes a list of names stored in an array. It will respond to a JavaScript query with the names that match what the user has typed so far. The names will be returned in XML format. For example, here is the output of the PHP program when searching for "smith":

```
<names>
<name>John Smith</name>
<name>Jane Smith</name>
</names>
```

Although the list of names is stored within the PHP program here for simplicity, in a real application it would more likely be stored in a database—and this script could easily be adapted to work with a database containing thousands of names. The PHP program is shown in Listing 11.6.

## LISTING 11.6 The PHP Code for the Live Search Example

```php
<?php
header("Content-type: text/xml");
$names = array (
"John Smith", "Jane Smith", "Jane Tillman",
"Abraham Lincoln", "Sally Johnson", "Kilgore Trout",
"Bob Atkinson", "Joe Cool", "Dorothy Barnes",
"Elizabeth Carlson", "Frank Dixon", "Gertrude East",
"Harvey Frank", "Ingo Montoya", "Jeff Austin",
"Lynn Killington", "Michael Washington", "Nancy West" );
echo "<?xml version=\"1.0\" ?>\n";
echo "<names>\n";
while ( list($k,$v)=each($names)) {
if (stristr($v,$_GET['query'])) {
echo "<name>$v</name>\n";
}
}
echo "</names>\n";
?>
```

You've seen PHP scripts before but haven't gone full steam ahead with PHP (that's up next), so here's a summary of how this program works:

- The header statement sends a header indicating that the output is in XML format. This is required for XMLHttpRequest to correctly use the responseXML property.
- The $names array stores the list of names. You can use a much longer list of names without changing the rest of the code.
- The program looks for a GET variable called query and uses a loop to output all the names that match the query.
- Save the PHP script as search.php in the same folder as the HTML file. You can test it by typing a query such as search.php?query=John in the browser's URL field. Use the View Source command to view the XML result.

## The JavaScript Front End

Finally, the JavaScript for this example is shown in Listing 11.7.

## LISTING 11.7 The JavaScript File for the Live Search Example

```javascript
// global variable to manage the timeout
var t;
// Start a timeout with each keypress
function startSearch() {
    if (t) window.clearTimeout(t);
    t = window.setTimeout("liveSearch()", 200);
}

// Perform the search
function liveSearch() {
    // assemble the PHP filename
    query = document.getElementById("searchlive").value;
    filename = "search.php?query=" + query;

    // Display Results will handle the Ajax response
    ajaxCallback = displayResults;

    // Send the Ajax request
    ajaxRequest(filename);
}

// Display search results
function displayResults() {
    // remove old list
    ul = document.getElementById("list");
    div = document.getElementById("results");
    div.removeChild(ul);

    // make a new list
    ul = document.createElement("ul");
    ul.id = "list";
    names = ajaxreq.responseXML.getElementsByTagName("name");
    for (i = 0; i < names.length; i++) {
        li = document.createElement("li");
        name = names[i].firstChild.nodeValue;
        text = document.createTextNode(name);
        li.appendChild(text);
        ul.appendChild(li);
    }
    if (names.length == 0) {
        li = document.createElement("li");
        li.appendChild(document.createTextNode("No results"));
        ul.appendChild(li);
    }

    // display the new list
    div.appendChild(ul);
}

// set up event handler
obj = document.getElementById("searchlive");
obj.onkeydown = startSearch;
```

This script includes the following components:

- A global variable, t, is defined. This stores a pointer to the timeout used later in the script.
- The startSearch() function is called when the user presses a key. This function uses setTimeout() to call the liveSearch() function after a 200-millisecond delay. The delay is necessary so that the key the user types has time to appear in the search field.
- The liveSearch() function assembles a filename that combines search.php with the query in the search field and then launches an AJAX request using the library's ajaxRequest() function.
- The displayResults() function is called when the AJAX request is complete. It deletes the bulleted list from the <div id="results"> section and then assembles a new list using the W3C DOM and the AJAX results. If there are no results, it displays a "No results" message in the list.
- The final lines of the script set up the startSearch() function as an event handler for the keydown event of the search field.

## Making It All Work

To try this example, you'll need three files on a web server: ajax.js (the library), search.js (the search script), and the HTML file. Figure 11.2 shows this example in action.

![](img/fd1a045802321d7c8ab685a617971216_310_0.png)

FIGURE 11.2 The live search example as displayed in the browser.

## Using jQuery's Built-In Functions for AJAX

Having learned (and practiced) the "long" way of implementing AJAX requests in your website, you should know that jQuery has its own built-in functions for performing the same tasks. If you are already using jQuery, the following code snippets should make your programming life a lot easier.

### NOTE

Of course, you can also include the jQuery library just to use its AJAX-related functionality, but if you do so, recognize you're requiring the user's browser to download a lot of code that you otherwise will not be using.

There are numerous AJAX-related jQuery functions and methods, which you can read about in great detail at http://api.jquery.com/category/ajax/. For the purposes of a quick introduction, the following three jQuery shorthand methods enable you to do most of what you need in a basic AJAX implementation. To try these examples, you need to load the jQuery library via a <script> tag, as you learned in Chapter 10, "The Basics of Using jQuery".

The first of these shorthand methods is load(), which enables you to get a document from the server and display it "as is." This method is useful if you have a set of static HTML pages that you want to piece together to form a cohesive view. For example, in the code that follows, the jQuery load() method gets the content from the file on the server called newContent.html and replaces the text of the element with an ID value of newContentHere with the content that is in the newContent.html document:

```javascript
$(function() {
    $("#newContentHere").load("newContent.html");
});
```

If all of that seems a little too magical—if it hides the functionality from view and gives you less control than you would like—there are two other jQuery shorthand methods that provide more opportunities for AJAX scripting, both of which provide you with more control over what is going on. The get() and post() methods in jQuery enable you to specify a target script to either GET or POST as well as to send parameters and values along with your request.

In the example that follows, the get() jQuery method is used to send two parameters to the script called serverScript.php, via the GET HTTP method. These parameters are called param1 and param2, with values of value1 and value2, respectively. When the request has been made and has returned a result, an alert is displayed.

```javascript
$.get("serverScript.php",
    {param1: "value1", param2: "value2"},
    function(data) {
        alert("Server responded: " + data);
    }
);
```
