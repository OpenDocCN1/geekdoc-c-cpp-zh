# Links (a)

| Element | a |
| :--- | :--- |
| Description | Anchor or link (inline) |
| Syntax | `<a href="URL">content</a>` |

A hyperlink (or link for short) is a one-way connection from one web page to another. Links are one of the simplest yet most crucial aspects of the web, since links allow the user to travel between related pages. The a element (short for "anchor"), one of HTML's most important and frequently used elements, designates a link to another page. Example 2.11 shows the code for a link.

```
```html
<p>
<a href="http://www.imdb.com/">IMDB</a> is
a great resource to find out information about movies.
</p>
```
```

IMDB is a great resource to find out information about movies.

# Example 2.11 Link

The URL specified in the href attribute (in the above code, http://www.imdb.com/) is called the target of the link. If you click the link, the browser will navigate to this destination web page. While hovering the mouse over the link, the browser displays the link's destination URL in its bottom status bar. Like the src attribute of an image, the href value can be an absolute or relative URL.

| Name | Value | Description |
| :--- | :--- | :--- |
| href | URL | Destination URL of link |

# Table 2.3 Commonly Used a Attributes

The content inside the a element ("IMDB" above) is what will be displayed on the page. By default the browser displays link text with an underline and a different color such as blue or purple. The browser also changes the mouse cursor to a hand when the user hovers over the link.

An image can also be used as a link. To do this, place an img element inside an a element. Example 2.12 demonstrates this.

```
```html
<p>
<a href="http://www.imdb.com/">
<img src="http://i.imdb.com/images/nb15/logo2.gif" alt="IMDB logo" />
</a>
is a great resource to find information about movies.
</p>
```
```

![](bbox=[0.07, 0.8, 0.27, 0.87])

is a great resource to find information about movies

# Example 2.12 Image as link