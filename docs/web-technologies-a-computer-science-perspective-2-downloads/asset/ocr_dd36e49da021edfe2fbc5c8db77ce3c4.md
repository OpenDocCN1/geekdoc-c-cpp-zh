You may be wondering why an element is called an anchor. According to Chapter 12 of the HTML 4.01 recommendation, [W3C-HTML-4.01]: “A link has two ends—called anchors—and a direction. The link starts at the “source” anchor and points to the “destination” anchor, which may be any Web resource . . . ”

What we have seen so far is the use of a as a source anchor. In XHTML, a destination anchor is specified by including an id attribute in the start tag of an element. So, for example, an element such as

```
<a id="section1"></a>
```

could be included in a document, perhaps immediately before an h1 element with content Section 1. The syntax for legal strings that can be assigned to id attributes is given in Section 2.10.2. Also, note that HTML 4.01 browsers expect the name of a destination anchor to be specified using the name attribute of the a element rather than id. So it is wise to include specifications for both attributes, using the same value for both:

```
<a id="section1" name="section1"></a>
```

Furthermore, an attribute value that is intended to be used to identify a destination anchor should begin with a letter and consist entirely of letters, digits, and the four characters . : - _ (underscore, colon, period, and hyphen).

To specify an anchor as the destination of a hyperlink, a string consisting of the anchor identifier with a preceding crosshatch (#) is appended to a URL specifying the document containing the anchor (recall that such a string is called the fragment of the URL). So, for example, if a page with this destination anchor was at the URL http://www.example.org/PageWithAnchor.html, then the anchor could be referenced by a source anchor such as

```
<a href="http://www.example.org/PageWithAnchor.html#section1">...
```

If the hyperlink corresponding to this source anchor is clicked, the browser will load the referenced document and automatically scroll the page so that the location of the anchor specified by the fragment identifier is at the top of the page (or so that the page is scrolled to the bottom if the anchor is near the end of the page). Of course, if no anchor is specified in a URL, the browser scrolls the page so that the top of the page is at the top of the window. In essence, in this situation the browser acts as if there is a destination anchor at the very top of the document. We’ll cover a shorter syntax for URLs containing fragments in Section 2.5.

# 2.4.7 Comments

A comment in HTML, like comments in other computer languages, is something that is intended to be read by programmers but to be ignored by the software processing the document. The comment in our example is

```
<!-- Notice that img must nest within a "block" element, such as p -->
```