
quickly, because it will know how much screen space to allocate to the image before it downloads the image file. Example 2.10 demonstrates an image with additional attributes set.

```html
<p>
I wish I could snowboard as well as this guy:
<img src="images/snowboarder.jpg" alt="a snowboarder"
title="snowboarding picture from sierrasnowboard.com"
width="400" height="120" />
</p>
```

![](img/b9238616310716971170a44e5b96fc70_41_0.png)

I wish I could snowboard as well as this guy:

### Example 2.10 Image with additional attributes

Some new web programmers mistakenly place a leading / on a relative URL. For example, consider the following two URLs, the first to a web page called index.html and the second to an image called smiley.gif located in the images subfolder relative to the web page:

```
http://www.example.com/mysite/files/index.html
http://www.example.com/mysite/files/images/smiley.gif
```

If the author of index.html wants to display smiley.gif, the following is wrong:

```html
<img src="images/smiley.gif" alt="smiley face" />
```

The problem is with the leading / character. The browser looks for the file smiley.gif in the images subdirectory of the web site's root directory. The path the browser tries to load is:

```
http://www.example.com/images/smiley.gif
```

If the browser fails to fetch an image file, it displays its alt text instead, or if there is no alt text, an X icon. When you see this, right-click it in your browser and select View Image or Properties, as shown in Figure 2.3. From there you can see the image's complete URL. Below is the code the developer intended:

```html
<img src="images/smiley.gif" alt="smiley face" />
```

![](img/b9238616310716971170a44e5b96fc70_41_1.png)

### Figure 2.3 Image element properties in Firefox

## Links (a)

| Element | a |
| :--- | :--- |
| Description | Anchor or link (inline) |
| Syntax | `<a href="URL">content</a>` |

A hyperlink (or link for short) is a one-way connection from one web page to another. Links are one of the simplest yet most crucial aspects of the web, since links allow the user to travel between related pages. The a element (short for "anchor"), one of HTML's most important and frequently used elements, designates a link to another page. Example 2.11 shows the code for a link.

```html
<p>
<a href="http://www.imdb.com/">IMDB</a> is
a great resource to find out information about movies.
</p>
```

IMDB is a great resource to find out information about movies.

### Example 2.11 Link

The URL specified in the href attribute (in the above code, http://www.imdb.com/) is called the target of the link. If you click the link, the browser will navigate to this destination web page. While hovering the mouse over the link, the browser displays the link's destination URL in its bottom status bar. Like the src attribute of an image, the href value can be an absolute or relative URL.

| Name | Value | Description |
| :--- | :--- | :--- |
| href | URL | Destination URL of link |

### Table 2.3 Commonly Used a Attributes

The content inside the a element ("IMDB" above) is what will be displayed on the page. By default the browser displays link text with an underline and a different color such as blue or purple. The browser also changes the mouse cursor to a hand when the user hovers over the link.

An image can also be used as a link. To do this, place an img element inside an a element. Example 2.12 demonstrates this.

```html
<p>
<a href="http://www.imdb.com/">
<img src="http://i.imdb.com/images/nb15/logo2.gif" alt="IMDB logo" />
</a>
is a great resource to find information about movies.
</p>
```

![](img/b9238616310716971170a44e5b96fc70_42_0.png)

is a great resource to find information about movies

### Example 2.12 Image as link

To indicate a link on an image, many browsers (though not Apple's Safari) place a colored border around it and change the mouse cursor to a hand when hovered over it. If you don't like the border, we'll learn how to remove it in the next chapter.

### Don't Be a Newb
Choose descriptive link text

![](img/b9238616310716971170a44e5b96fc70_43_0.png)

Lots of web pages have links with non-descriptive text such as "Click here to check your course schedule," where the word "here" is the link. This is poor web design. A better design is to use link text that describes the page being linked to, such as, "Please check your course schedules before March 15." Better yet would be putting the important link text first, such as, "Course schedules" (please check yours before March 15!)"

Not only is this easier to read and easier for the user to know at a glance what the link targets, but it also makes the web page easier for search engines to understand. If a search engine such as Google examines your web site, it will see that the link goes to a page about course schedules. This will make Google's algorithms more likely to include your link higher in the search results for a query of "course schedules". And who doesn't want a higher Google ranking?

## Line Breaks (br)

| Element | br |
| Description | Line break (inline) |
| Syntax | <br /> |

As we saw in the p element section, browsers ignore line breaks in most elements. You can force a line break by placing a br tag in the element's content. This is another example of an empty tag, so it is written as <br />. Example 2.13 demonstrates the usage of the br element and the resulting output. Notice that a br tag ends a line even if more text appears later on that line of the source code, as in the second line inside the paragraph code.

```html
<p>
Remember compliments you receive. <br />
Forget the insults. <br /> If you succeed
in doing this, tell me how.
</p>
```

Remember compliments you receive
Forget the insults.
If you succeed in doing this, tell me how.

### Example 2.13 Manual line breaks

### Don't Be a Newb
Line break ≠ paragraph break

![](img/b9238616310716971170a44e5b96fc70_43_1.png)

Some programmers overuse the br tag whenever they want to go to the next line in their page's text. This is a misuse of the br tag. Manual line breaks aren't needed to wrap lines of text in a paragraph; the browser will do this for you. Also, don't use a line break just because you want to create a vertical blank space between two pieces of content. Example 2.14 demonstrates the objectionable technique, and Example 2.15 shows a better version of the same code.

```html
<p>
This is the first paragraph of my essay <br />
<br />
and this is the second paragraph, boy is it interesting <br />
<br />
and here is yet another paragraph,
probably the 3rd but I lost count
</p>
```

### Example 2.14 Overuse of br tag

```html
<p>This is the first paragraph of my essay</p>
<p>and this is the second paragraph, boy is it interesting</p>
<p>
and here is yet another paragraph,
probably the 3rd but I lost count
</p>
```

### Example 2.15 Corrected text with p tags

Here's a simple heuristic: If you ever place two br elements in a row, you're probably using bad style. Instead, separate the sections of text into separate block elements such as paragraphs. We'll learn how to set elements' margins in Chapter 4 to place arbitrary blank space between paragraphs.

## Emphasis (em, strong)

| Element(s) | Em | strong |
|---|---|---|
| Description | Emphasis (inline) | Strong emphasis (inline) |
| Syntax | `<em>content</em>` | `<strong>...</strong>` |

The em and strong elements specify content that should be emphasized. By default, browsers display em elements by italicizing the content and strong elements by bolding the content. Example 2.16 demonstrates both elements.

```html
<p>
HTML is <em>really</em>, <strong>REALLY</strong> fun!
</p>
```

HTML is really, REALLY fun!

### Example 2.16 Emphasis

It may be tempting to think of em as the "italic" tag and strong as the "bold" tag because they are usually displayed that way. But it's important to emphasize that tags aren't just used to indicate formatting; they are used to specify the semantics (meaning) of content. The em and strong tags indicate that their content should be emphasized in some way by the browser. The browser might choose to emphasize them by changing their color, or by making the text size larger, rather than by
