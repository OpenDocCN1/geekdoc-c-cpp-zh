```
// set all paragraphs to have a yellow background color
var allParagraphs = document.getElementsByTagName("p");
for (var i = 0; i < allParagraphs.length; i++) {
    allParagraphs[i].style.backgroundColor = "yellow";
}
```

# Example 9.34 Getting elements by name

The DOM node selection methods actually exist for every DOM element object (not just the parent document object). You can call these methods on any element inside the DOM to select only those sub-elements contained within the element. For example, the following HTML code contains 3 paragraphs, the latter 2 of which will be returned by the JavaScript code in Example 9.35.

```
<p>This paragraph won't be affected!</p>
<div id="footer">
<p>1234 Street</p>
<p>Atlanta, GA</p>
</div>
```

```
var footer = document.getElementById("footer");
var footerParagraphs = footer.getElementsByTagName("p");
for (var i = 0; i < footerParagraphs.length; i++) {
    footerParagraphs[i].style.backgroundColor = "yellow";
}
```

# Example 9.35 Selecting elements within another element

# Example Program: Searchable Text

Many sites want a Search feature that allows the user to search for a given string or keyword in a page. Suppose we have set up a fan site about our favorite sports team and want the site to have such a feature. The site's main text content is placed into paragraphs inside a div with an id of main.

Example 9.36 shows the initial HTML code and its appearance in the browser.

We'd like to make it so that the Search highlights in yellow any paragraph containing the phrase that is searched for. Before starting with JavaScript, let's set up a CSS class for highlighted paragraphs with the desired appearance. That way, in our JS code we can unobtrusively set matching paragraphs to use the CSS class rather than setting all of the style properties using the DOM. Example 9.37 shows the CSS code. (We'd also have to insert a 1ink tag in the HTML page's header to attach this CSS file to the page.)