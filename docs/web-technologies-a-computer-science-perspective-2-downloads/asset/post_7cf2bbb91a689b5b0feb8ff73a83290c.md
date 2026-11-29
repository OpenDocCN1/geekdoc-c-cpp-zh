
By the way: if you don't know the pixel dimensions of an image that you want to include in an HTML document, you can load the image into Mozilla, right-click on it, and select Properties from the pop-up context menu. The dimension of the image in pixels will be displayed, along with other information.

Each image will by default be placed at the location of its `img` element in the document without any preceding or trailing line breaks. In other words, the browser by default includes each image in the document as if it were a single character. This default behavior can be overridden by the `style` attribute. For example, the `img` element in Figure 2.12 causes the associated image to be displayed side by side with text, as illustrated in Figure 2.13.

## 2.4.6 Links: The a Element

Finally, we come to the core “hypertext” part of HTML: the `a`, or *anchor*, element (the reason for this name will be discussed in a moment). This element is the primary means of creating a clickable link (a *hyperlink*) within a document. The anchor in our example appeared in the following context:

```
See <a href="http://www.w3.org/TR/html4/index/elements.html">the W3C HTML 4.01 Element Index</a> for a complete list of elements.
```

Most browsers display the textual content of an anchor element underlined and in a distinctive color, and the browser’s cursor will normally change in some way when placed over this content to indicate that it is a hyperlink (although the default appearance of a hyperlink can be changed using style sheets). The `href` attribute of an anchor element specifies the URL of a document to be requested via the HTTP GET method if the link corresponding to the anchor is clicked by the user. When the browser receives a document in the HTTP response to this request, it will by default display this new document in place of the one containing the hyperlink. This default behavior can be overridden by certain attribute settings, as we’ll learn later. In order to avoid possible browser incompatibilities, it is best to have no leading or trailing white space in the content of an anchor element, as shown.

Although the content of an anchor is typically text, anchor elements can also contain certain other elements. Images are probably the most frequent alternative to text within anchors. As an example of including an image in an anchor, consider the following HTML taken from the W3C site (these lines of markup can be included in any XHTML 1.0 document that passes the W3C’s validator tests):

```
<a href="http://validator.w3.org/check/referer"><img src="http://www.w3.org/Icons/valid-xhtml10" alt="Valid XHTML 1.0!" height="31" width="88" /></a>
```

This markup causes a graphics-capable browser to display an image that, when clicked, will cause the browser to generate an HTTP request for the URL specified as the value of the `href` attribute of the anchor.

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

## 2.4.7 Comments

A comment in HTML, like comments in other computer languages, is something that is intended to be read by programmers but to be ignored by the software processing the document. The comment in our example is

```
<!-- Notice that img must nest within a "block" element, such as p -->
```

As shown, a comment begins with the string of characters <!--, which must contain no white space. A comment ends with the string -->, again with no white space.

For obscure reasons related to XML's derivation from SGML, a pair of consecutive hyphens is not allowed following the initial <!-- of a comment except as part of the --> that closes the comment. So don't do anything like this:

```
<!-- This is NOT
-- a good comment.
-->
```

or even this:

```
<!-- Can't end with more than two hyphens! -->
```

## 2.4.8 Nesting Elements

Figure 2.12 shows several examples of element nesting, that is, including one element as part of the content of another element. For example, the markup

```
<tt><strong>hr</strong></tt>
```

nests a strong element within a tt element. This means that the text that is the content of the strong element will be displayed in a monospace font (every character has the same width) as well as a bold typeface (or some other "strong" fashion). Furthermore, in our example, both of these elements are part of the content of a p element. There is no HTML-imposed limit on the number of child elements that can be contained within a parent element or on the maximum depth of nesting of elements within a document. However, XHTML does require that every inner element must be ended before its enclosing outer element ends. So, for example,

```
<tt><strong>hr</tt></strong>
```

is not valid XHTML, even though most browsers will properly display the content.

It is also important to know which elements can and cannot nest within other elements. To a large extent, element nesting is related to which of two categories an element falls into, block or inline. Conceptually, a block element is an element such as p for which preceding and trailing line breaks are automatically generated by the browser. An inline element is one such as span that causes no automatic line break. In terms of nesting, generally speaking, block elements may have children that are either block or inline elements, but the children of inline elements must themselves be inline elements. So, nesting a strong element within a tt element is valid because both tt and strong are inline elements, but

```
<tt><p>hr</p></tt>
```

is invalid because we cannot nest the block element p within the inline element tt.

In Figure 2.12 I have put the start and end tags of block elements on lines by themselves, while for the most part I have written the tags for inline elements, well, “in line.” If you compare this figure with Figure 2.13, the automatic line breaking effect of block elements should be apparent. As an aside, since the `br` element also generates a line break, you might conclude that it’s a block element. However, generation of a line break is implicit for block elements, while for `br` it is the explicit purpose of the element. Therefore, `br` is considered an inline element.

As noted in the comment in Figure 2.12, the `img` element cannot appear directly as a child of the `body` element of a document. This is because—with few exceptions—the children of the `body` element must belong to the block category.

The detailed rules concerning how elements nest vary somewhat between HTML versions, and can be expected to continue to change somewhat in the future. After you have learned how to read XML grammars later in this chapter, you will be able to read the source for yourself to know exactly what the nesting relationships are in any version of XHTML. So I will not attempt to provide all of those details here. However, we will look in later sections at several types of elements—lists, tables, framesets, and forms—that each have fairly well-defined nested element content. Before moving to those elements, though, we will cover some details about URLs that are important for every HTML developer to understand.

## 2.5 Relative URLs

As we have seen, URLs are used as the values of some attributes in HTML documents. In this section, we’ll look more closely at the forms of URLs that may be used as values within HTML documents and at how URLs are interpreted by web servers such as Tomcat.

First, recall that by default the `webapps/ROOT` subdirectory within your JWSD 1.3 installation directory is the document base for the root URL path / of your Tomcat web server. In other words, given that you have installed a default JWSD 1.3 on your machine and have started Tomcat, browsing on your machine to the URL `http://localhost:8080/MultiFile.html` will cause your server to look for a file named `MultiFile.html` in the `webapps/ROOT` directory.

Now let’s assume that you have placed a file named `MultiFile.html` in your Tomcat ROOT directory that is identical to the document in Figure 2.12 except that the `src` attribute specification of the `img` element is changed to

```
src="valid-xhtml10.png"
```

> (MultiFile.html is available for download from the textbook Web site listed in the Preface.) Furthermore, assume that you have placed a file (also available at the textbook site) named `valid-xhtml10.png` in the `ROOT` directory, and that this file contains the graphic shown in the lower right corner of Figure 2.13. Then if you browse to `http://localhost:8080/MultiFile.html`, you should see content identical to that shown in Figure 2.13.

As you might guess, the reason that this works is that the browser interprets a `src` attribute value that looks like a file name—such as `valid-xhtml10.png`—as shorthand
