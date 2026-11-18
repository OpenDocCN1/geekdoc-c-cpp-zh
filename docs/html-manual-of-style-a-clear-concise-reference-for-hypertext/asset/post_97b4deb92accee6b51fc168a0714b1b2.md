
![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_40_0.png)

## Figure 2.2: A web page with a heading and paragraph

In this example, another CSS rule has been added to the style element in the head of the document, and some additional markup has been added to the elements in the document body. The class attribute added to the paragraph element (class="intro-text") is one of three attributes that can be used to associate an HTML element with a set of CSS rules. One of the places CSS rules can appear is in a style element in the document head. In Example 2.2, the second style rule says that any element having a class attribute with the value "intro-text" should be rendered in a 12-point sans-serif font. By default, this is usually the Arial or Helvetica typeface, but the readers of the page can set their browser's preferences to other fonts.

Inside the paragraph element are two other HTML elements. The first looks rather strange because it appears to be a start tag for an element, but it is not paired with an end tag. That's exactly what it is. The break element, <br/>, inserts a line break into the text, which is like pressing Shift-Enter in Microsoft Word. The break element is an example of a self-closing HTML element. Because a line break, unlike a heading or paragraph, cannot contain any content, there's not much point in having a corresponding end tag to create a container. The image tag is another important self-closing HTML element.

In the second line of the paragraph element, the words "I promise" are emphasized by being enclosed in the emphasis element, <em></em>. The default behavior is to render the enclosed text in italics. Unlike the heading and paragraph elements, the emphasis element is an inline element. It does not change the flow of text. Headings and paragraphs are block elements and have box properties that inline elements do not have, such as height, width, margins, and padding.

The HTML5 specification is structured so that the HTML elements of any web page can be described in a hierarchical tree diagram with the html element as the root, the head and body elements as the main trunks, and the rest sprouting as branches to leaves of content. A browser—or for that matter, any software parsing a web page—builds this tree structure in its memory. This in-memory representation is called the Document Object Model (DOM).

## PAGE STRUCTURE AND THE DOM

In HTML5, the DOM is central to the interpretation of an HTML document and its presentation as a web page. The DOM provides a map of the structure of an HTML document and describes how its various parts work together. The DOM also provides interfaces for assigning CSS styles to various page elements and methods that can be called to dynamically manipulate those elements using JavaScript or some other scripting language.

The language of the DOM is different from the language of HTML. It is like a marriage of two people with different family backgrounds. HTML comes from the family of markup languages, whereas the DOM family background is object-oriented programming. In HTML, the web page is composed of elements, and elements can have attributes. In working with the DOM, each HTML element and attribute becomes a DOM object, and the HTML attribute values become properties of those objects.

Your favorite browser has a DOM built in—probably more than one. Most browsers use the W3C's DOM, but HTML is still evolving. "Edge" conditions exist in which browsers differ in their interpretation of a given bit of HTML. This is like a natural language such as English, where the word "knickers" means something different in the United Kingdom than it does in the United States. Fortunately, browsers are allowed to gracefully ignore any markup they can't understand and not be embarrassed by the encounter. Humans are not so lucky. We have an obligation to write code that makes sense to all web user agents—browsers, robots, and authoring tools.

On a web page, every HTML element corresponds to a DOM object, and the HTML attributes of the elements are properties of their DOM objects. If an HTML element is contained inside another HTML element, the nested, inner object is considered a property of the outer, containing object. It is referred to as a child of the containing object, and the containing object is referred to as the parent object. The text content inside any HTML element is also considered a property of its parent DOM object. Each object has one and only one parent object, except for the window object corresponding to the outermost HTML element.

The window object is the window or tab that is currently active in your browser. The web page loaded into the window corresponds to a document object. All the various elements of the web page defined by the HTML markup are objects and can be accessed by scripts and styled by CSS.

## Example 2.3: An HTML page with CSS rules and HTML attributes

```
<!DOCTYPE html>
<html>
<head>
<title>Example 2.3</title>
<style>
h1 {
text-align: center;
color: darkblue;
}
.intro-text { font: 12pt sans-serif; }
</style>
</head>
<body>
<h1>Hello World Wide Web</h1>
<p class="intro-text">
Welcome to this webpage,<br/>
It's <em>so</em> nice to see you.
</p>
<hr/><!-- horizontal rule -->
</body>
<!-- function to make the text red when clicked -->
<script type="text/javascript">
document.body.onclick = function () {
document.body.style.color = 'red';
}
</script>
</html>
```

![](img/0ebe22efbc8b3f8cbe6a83ceaf542486_43_0.png)

## Figure 2.3: A web page that responds to a mouse click

First, note that another rule has been added to the CSS style container in the document head section for the h1 element:

```
color: darkblue;
```

This CSS rule renders any of the page's level-one headings in a dark blue color. Also, a horizontal rule has been added below the paragraph using the self-closing element <hr/>. You can't miss it. It is next to the comment <!-- horizontal rule -->. Comments are an important part of any web page and should be used frequently to help other people understand what the code is supposed to do. Browsers ignore comments, which do not affect the display of the page in any way. Robots are free to ignore comments or to make of them what they will.

At the end of Example 2.3, a script container has been added after the closing body tag, following a comment describing what the JavaScript is supposed to do:

```
<script type="text/javascript">
document.body.onclick = function () {
    document.body.style.color = 'red';
}
</script>
```

The script consists of a single statement that adds a behavior to the document body element. When the reader clicks the document, the text turns red. Try this out in your favorite browser, and you will notice some behavior that you might not have expected:

- First, the mouse must be clicked on or above the horizontal rule that marks the end of the document body. Clicking below the horizontal rule will not have any effect. It is just extra space the browser put there because the document is shorter than the browser window.
- The window's width does not matter. The document will always occupy the window's full width. A click will work anywhere above the rule, except at the very edges of the page. This is because there is space between the document's window and the body content. This space is called padding.
- The heading text does not change color when you click in the body. This is due to the cascading nature of CSS. Child objects inherit properties from their parents but can override and add to them. So, even though the level-one heading is inside the document body, the heading text does not change to red because a more specific CSS rule takes precedence.
- After the paragraph text changes to red, there's no going back for the user, short of reloading the page. It is not that the change is permanent. It is just because no behavior has been defined to allow users to go back to the initial state.

The JavaScript code does not in any sense "live" in the space after the document body. Script elements can appear anywhere in an HTML document. In Example 2.3, the script code must be placed after the body element because the browser executes scripts as they are encountered in the source code. It would be an error to reference an object before it is fully defined. There are other ways to accomplish this, including calling JavaScript functions within the HTML code using special HTML event-handling attributes. Also, external JavaScript libraries, such as jQuery, provide a means to execute functions when the document is "ready"—that is, when all the DOM objects are fully defined. This allows code to be placed apart from the HTML source. Without going into the details of jQuery syntax, the equivalent jQuery code to define the body behavior of Example 2.3 would look like this:

```
<script type="text/javascript">
jQuery(document).ready(function () {
    jQuery("body").click(function () {
        jQuery("body").css('color', 'red');
    });
});
</script>
```
