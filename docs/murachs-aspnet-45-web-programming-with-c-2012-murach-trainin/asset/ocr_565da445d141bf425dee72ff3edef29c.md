# The HTML and CSS skills that you need

Although this book assumes that you are already familiar with HTML and CSS, the next six topics present a quick review of the HTML and CSS skills that you need for developing web applications. If you don't already have these skills, we recommend Murach's HTML5 and CSS3 as a companion to this book.

# How to code HTML elements

Figure 3-4 shows how to code HTML elements like those in the table within an HTML document. To start, each HTML element is coded within a tag that starts with an opening bracket (<) and ends with a closing bracket (>). For example, <h1>, <p>, and <br> are all HTML tags.

Most HTML elements are made up of three parts. The start tag marks the start of the element. It consists of the element name (such as h1) plus one or more optional attributes (such as id or class) that provide additional information for the tag. After the start tag is the content, which is the text or other data that makes up the element. After the content is the end tag that marks the end of the element. The end tag consists of a slash followed by the element's name.

Not all HTML elements have content and end tags, though. For instance, the <br> and <img> elements don't have closing tags. These can be referred to as self-closing tags.

Most attributes are coded with an attribute name, an equals sign, and a value in quotation marks, as shown in the second group of examples in this figure. Here, for example, the <> element has an href attribute that provides the URL that the link should go to when it is clicked, as well as a title attribute that provides the content for the link.

Boolean attributes, however, can be coded with just the name of the attribute. For instance, the checked attribute for the input element in the second group indicates that the checked attribute is “on”, so the check box that this element represents will be checked. If a Boolean attribute isn’t coded, the attribute is considered to be “off”.

You can also code comments within an HTML document as shown in the second last example in this figure. That way, you can describe sections of code that might be confusing. You can also use comments to comment out a portion of HTML code. That way, the code is ignored when the web page is displayed in a browser. That can be useful when testing a web page.

If you want to code a space within a line that the web browser doesn’t ignore, you can use &nbsp; (for non-breaking space) as shown in the last example in this figure. This is just one of the many character entities that you can use to display special characters in HTML, and Visual Studio automatically puts these characters into the empty cells of each row when it generates a table. Note that each character entity starts with an ampersand (&) and ends with a semicolon (;).

In the table at the top of this figure, you can see that some of the elements are block elements and some are inline elements. The difference is that by default