
(either in a list or as graphical icons) next to one another if at all possible and definitely avoid presenting more than seven at once. Amazon.com gets a pass here because it is an Internet superstore and users expect a lot of “departments” in which to shop when they get there. But when you need to present more than seven links in a navigation list, break them into multiple lists with a separate heading for each of the five to seven items, as you saw in the Amazon.com example in Figure 27.6.

It will also help your readers navigate your site without confusion if you avoid putting any page more than two (or, at most, three) links away from the main page. You should also always send readers back to a main category page (or the home page) after they’ve read a subsidiary page. In other words, try to design somewhat of a flat link structure in which most pages are no more than one or two links deep. You don’t want visitors to have to rely heavily, if at all, on their browsers’ Back buttons to navigate through your site.

## Writing Maintainable Code

If you’ve ever done any programming before reading this book, you already know how important it is to write code that can be maintained—that is, you or someone else should be able to look at your code later and not be utterly confused by it. The challenge is to make your code as immediately understandable as possible. There will come a time when you’ll look back on a page that you wrote and you won’t have a clue what you were thinking or why you wrote the code the way you did! Fortunately, there is a way to combat this problem of apparent memory loss!

NOTE

To include comments in a JavaScript script, put // at the beginning of each comment line. (No closing tag is needed for JavaScript comments.) In style sheets, start comments with /* and end them with *.

The HTML <!-- and --> tags will not work properly in scripts or style sheets!

You can and should, however, include one <!-- tag just after a <script> or <style> tag, with a --> tag just before the matching </script> or </style>. This hides the script or style commands from older browsers that would otherwise treat them as regular text and display them on the page.

## Documenting Code with Comments

Whenever you develop an HTML page or JavaScript snippet, keep in mind that you or someone else will almost certainly need to make changes to it someday. Simple text web pages are usually easy to read and revise, but complex pages with graphics, tables, and other layout tricks can be quite difficult to decipher.

To see what I’m talking about, visit just about any page in a web browser and view its source code. Using Internet Explorer, click the View menu, and then click Source. Using Firefox, click the View menu, and then click Page Source. You might see a jumbled bunch of code that is tough to decipher as pure HTML. This might be due to the fact that the markup has been generated dynamically by content management software systems. Or it might be due to the fact that its human maintainer has not paid attention to structure, ease of reading, code commenting, and other methods for making the code readable by humans. For the sake of maintaining your own pages, I encourage you to impose a little more order on your HTML markup. The same goes for your JavaScript: Proper indentation is your (and your future development partner's) friend.

As you have seen in several different chapters throughout this book, you can enclose comments to yourself or your coauthors between <!-- and --> tags. These comments will not appear on the web page when viewed with a browser but can be read by anyone who examines the HTML code in a text editor or via web browser's View Source (or View Page Source) function. The following example provides a little refresher just to show you how a comment is coded:

```
<!-- This image needs to be updated daily. -->
<img src="headline.jpg" alt="Today's Headline" />
```

As this code reveals, the comment just before the <img /> tag provides a clue as to how the image is used. When someone reads this code, he knows immediately that this is an image that must be updated every day. The text in the comment is completely ignored by web browsers.

**TIP**

One handy usage of comments is to hide parts of a web page that are currently under construction. Rather than making the text and graphics visible and explaining that they're under construction, you can hide them from view entirely with some carefully placed opening and closing comment tags around the HTML you do not want to appear. This is a great way to work on portions of a page gradually and show only the end result to the world when you're finished.

It will be well worth your time now to go through all the web pages, scripts, and style sheets you've created so far and add any comments that you or others might find helpful when revising them in the future. Here's what to do:

## Commenting Your Code

- 1. Put a comment explaining any fancy formatting or layout techniques before the tags that make it happen.
- 2. Use a comment just before an <img /> tag to briefly describe any important graphic whose function isn't obvious from the alt message.
- 3. Consider using a comment (or several comments) to summarize how the cells of a <table> are supposed to fit together visually.
- 4. If you use hexadecimal color codes (such as <div style="color: #80408080">), insert a comment indicating what the color actually is (bluish-purple).
- 5. Place a comment near a JavaScript function that explains the purpose of that function.
- 6. Indent your comments to help them stand out and make both the comments and the HTML or JavaScript easier to read. Don't forget to use indentation in the HTML and JavaScript itself to make it more readable, too, as we'll discuss in the next section.

## Indenting Code for Clarity

I have a confession. Throughout the book I've been carefully indoctrinating you into an HTML code development style without really letting on. It's time to spill the beans. You've no doubt noticed a consistent pattern with respect to the indentation of all the HTML code in the book. More specifically, each child tag is indented to the right two spaces from its parent tag. Furthermore, content within a tag that spans more than one line is indented within the tag.

The best way to learn the value of indentation is to see some HTML code without it. You know how the song goes—"you don't know what you've got 'til it's gone." Anyway, here's a very simple table coded without any indentation:

```
<table>
<tr><td>Cell One</td><td>Cell Two</td></tr>
<tr><td>Cell Three</td><td>Cell Four</td></tr>
</table>
```

Not only is there no indentation, there also is no delineation between rows and columns within the table. Now compare this code with the following code, which describes the same table:

```
<table>
<tr>
<td>Cell One</td>
<td>Cell Two</td>
</tr>
<tr>
<td>Cell Three</td>
<td>Cell Four</td>
</tr>
</table>
```

This heavily indented code makes it plainly obvious how the rows and columns are divided up via <tr> and <td> tags.

TIP If you work with other people or plan on working with other people developing web pages, you should consider getting together as a group to formulate a consistent coding style. That way everyone is on the same page, pun intended.

Consistent indentation might even be more important than comments when it comes to making your HTML code understandable and maintainable. And you don't have to buy into this specific indentation strategy. If you'd rather use three or four spaces instead of two, that's fine. And if you want to thicken things up a bit and not indent content within a tag, that also works. The main thing to take from this is that it's important to develop a coding style of your own and then ruthlessly stick to it.

## Thinking About Version Control

If you've ever used Google Docs, you have encountered a form of version control; in Google Docs, Google automatically saves revisions of your work
