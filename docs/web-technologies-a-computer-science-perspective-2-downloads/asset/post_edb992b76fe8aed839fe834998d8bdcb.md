
Let's start with the document displayed when the blogger wants to log in and add an entry to the blog (Fig. 2.28). Notice that the left edges of the text boxes and button are aligned. As shown in Figure 2.29, this effect is produced by using a two-column table as the content of the form element, with the text labels in the left column of the table and the form controls in the right column. We'll learn another technique for aligning elements in the next chapter. One technique that you should avoid is using spaces to align elements (such as following the Password: label with several &nbsp; entity references). The problem with this approach is that, as we'll learn in the next chapter, different browsers may use somewhat different fonts to render the document, which could lead to spaces having different widths among browsers. So what appears aligned in one browser may look jagged in another.

If you view the log-in page in a browser and click the Log in button, you will receive an error message. This is because we haven't yet written the server-side software that will process the information entered into the log-in form. So, although the value Login of the action attribute represents a valid relative URL, the server has not yet been told how to respond to requests to the corresponding absolute URL. We'll cover server-side software development beginning in Chapter 6.

If the server-side software was operational and the blogger logged in successfully, the application next displays an add-entry page (Fig. 2.30). As you might expect, the markup for this document is very similar to that shown in Figure 2.29, so I won't show the markup here (it is in the file addentry.html in the case study example downloads). There is, however, one small problem with using the earlier table-in-form technique on this page: by default, browsers center each of the elements in a row of a table vertically. And because the body: label is in the same row as a multi-line text area, while I would like this label to appear immediately beneath the Title: label, it instead appears much farther down. We'll learn in the next paragraph how to fix this problem using a style property. The only other noteworthy aspect of this document is that it uses markup such as <b>&amp; to produce the tags displayed in the instructions at the top of the page. Using the markup <b> instead would of course have produced bold text rather than displaying the tag. (Yes, I described the application to recognize the b and i elements rather than strong and em; for an end-user application, the b and i elements are easily remembered and less likely to be mistyped.)

![](img/c6d57da9075e1512a2e36abf96b9b0f2_124_0.png)

FIGURE 2.28 Log-in screen for blogging application.

```
<!DOCTYPE html>
PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<!-- Login.html -->
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Login to My Own Blog!</title>
</head>
<body>
<h1>Login to My Own Blog to begin blogging!</h1>
<form action="Login" method="post">
<table border="0">
<tbody>
<tr>
<td>User Name:</td>
<td><input type="text" name="username" /></td>
</tr>
<tr>
<td>Password:</td>
<td><input type="password" name="pwd" /></td>
</tr>
<tr>
<td>&nbsp;</td>
<td><input type="submit" name="submit"
value="Log in" /></td>
</tr>
</tbody>
</table>
</form>
</body>
</html>
```

FIGURE 2.29 HTML document generating the log-in screen for the blogging application.

Finally, let's consider the page that visitors to the blog site will see, the view-blog page (Fig. 2.31). Because this is intended to be the page seen by default, I've named it index.html. The screen shot shown here is somewhat different than the one in Figure 1.12 in that the latter includes style information, which is covered in the next chapter. The overall structure of the body of the HTML markup for this page is shown in Figure 2.32. As shown, the page consists of three basic parts: a banner image at the top, followed by a one-row table split into two elements: a left element containing the blog entries, and a right element containing links (in a fuller implementation, this element might also contain profile information, off-site links, and much more). The style attribute is used to ensure that the contents of each of these elements is displayed beginning at the top of the table row, rather than centered. This avoids the problem we saw in the add-entry page with the body: label.

The image is wrapped in a div element in order to conform with the XHTML 1.0 DTD. If you look closely at Figure 2.31, you'll see that this image is not centered over the text of the document (it is more noticeable if the window is widened); we'll learn how to center elements in the next chapter.

![](img/c6d57da9075e1512a2e36abf96b9b0f2_126_0.png)

FIGURE 2.30 Page for adding blog entries.

Now let's consider the content of the left side of the table. Each blog entry consists of text representing the date and time when the entry was added, an h1 element containing the title of the entry, and text representing the body of the entry. A horizontal rule (hr) is used to separate entries. The first entry is

```
AUGUST 9, 2005, 5:04 PM EDT
<h1>I'm hungry!</h1>
<p>
Strange. I seem to get hungry about the same time
every day. Maybe it's something in the water.
</p>
<hr />
```

The links on the right side of the table are formatted as a nested list, as shown in Figure 2.33. One thing to notice is that the entity reference &amp; is used within the values of the last three href attributes. I actually want an ampersand (&) within these strings, but since the ampersand is an XML special character I must represent it via a reference. Also notice the use of the &nbsp; (nonbreaking space) reference within the text of the hyperlinks. This ensures that each month and year is displayed on a single line. Without this, the browser might split a month and year into separate lines, particularly if the browser window is narrowed.

![](img/c6d57da9075e1512a2e36abf96b9b0f2_127_0.png)

FIGURE 2.31 Screen displaying blog entries and navigation links.

```
<div>
<!-- Banner image -->
<img src="banner.gif" width="438" height="120"
alt="My Own Blog" />
</div>
<table border="0">
<tr>
<td><!-- Blog entries -->
<td style="vertical-align:top">
</td>
<td>
<!-- Side information -->
<td style="vertical-align:top">
...
</td>
</tr>
</table>
```

FIGURE 2.32 Structure of the body of the HTML document generating the view-blog screen.

```
<ul>
<li><a href="index.html">Home</a></li>
<li>Archives
<ul>
<li><a href="index.html?month=8&amp;year=2005">August&nbsp;2005</a></li>
<li><a href="index.html?month=7&amp;year=2005">July&nbsp;2005</a></li>
<li><a href="index.html?month=5&amp;year=2005">May&nbsp;2005</a></li>
</ul>
</li>
</ul>
```

FIGURE 2.33 Side-information markup for the view-blog screen.

The final version of the blogging application will have some additional pages for displaying error information. We'll look at those in later chapters as they're needed.

## 2.13 References

At this point, you know quite a bit about the basic syntax of HTML documents. You also know about the basic functionality of several elements and attributes, and you know how to use an XHTML DTD to determine how elements can relate to one another and what types of data can be used in attributes. There are still a number of HTML 4.01 elements and attributes that we haven't covered, and in fact most of those won't be covered in this book. But you should now understand HTML well enough to be able to learn about the remaining elements from the HTML language references given here.

The authoritative reference for the XHTML 1.0 language is actually contained in two online documents: [W3C-XHTML-1.0] and [W3C-XHTML-4.01]. The latter provides the semantic details of all of the various HTML 4.01/[XHTML 1.0] elements (click the Elements link at the top of the page for a complete table of elements with links to details of each). This reference also provides some examples of element usage. However, these are HTML 4.01 examples, and many are not syntactically correct XHTML 1.0, so you should not cut and paste these examples into your own XHTML documents. The former reference carefully explains the syntax of XHTML 1.0 and how this differs from HTML 4.01. A set of annotated DTDs for the XHTML 1.0 language flavors is available at [W3C-XHTML-DTDs]. The specification for relative URLs is contained in [STD-66]. W3C-recommended guidelines for designing web pages for access by users with disabilities are provided at [W3C-WAI].

In order to write real-world HTML applications, you should also be familiar with the idiosyncrasies of various browsers, which may not perfectly implement the XHTML 1.0 recommendation. Covering browser idiosyncrasies in detail is beyond the scope of this book. However, generally speaking, virtually all modern browsers support all of the elements of the HTML 4.01/XHTML 1.0 recommendations (one exception is that Internet Explorer 6 does not support the abbr element). So, as far as basic HTML markup is concerned,
