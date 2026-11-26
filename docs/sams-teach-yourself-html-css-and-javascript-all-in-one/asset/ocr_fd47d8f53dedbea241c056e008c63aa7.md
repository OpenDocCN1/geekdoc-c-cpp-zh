it might be due to the fact that its human maintainer has not paid attention to structure, ease of reading, code commenting, and other methods for making the code readable by humans. For the sake of maintaining your own pages, I encourage you to impose a little more order on your HTML markup. The same goes for your JavaScript: Proper indentation is your (and your future development partner's) friend.

As you have seen in several different chapters throughout this book, you can enclose comments to yourself or your coauthors between <!-- and --> tags. These comments will not appear on the web page when viewed with a browser but can be read by anyone who examines the HTML code in a text editor or via web browser's View Source (or View Page Source) function. The following example provides a little refresher just to show you how a comment is coded:

```
<!-- This image needs to be updated daily. -->
<img src="headline.jpg" alt="Today's Headline" />
```

As this code reveals, the comment just before the <img /> tag provides a clue as to how the image is used. When someone reads this code, he knows immediately that this is an image that must be updated every day. The text in the comment is completely ignored by web browsers.

**TIP**

One handy usage of comments is to hide parts of a web page that are currently under construction. Rather than making the text and graphics visible and explaining that they're under construction, you can hide them from view entirely with some carefully placed opening and closing comment tags around the HTML you do not want to appear. This is a great way to work on portions of a page gradually and show only the end result to the world when you're finished.

It will be well worth your time now to go through all the web pages, scripts, and style sheets you've created so far and add any comments that you or others might find helpful when revising them in the future. Here's what to do:

# Commenting Your Code

+   1. Put a comment explaining any fancy formatting or layout techniques before the tags that make it happen.
+   
+   2. Use a comment just before an <img /> tag to briefly describe any important graphic whose function isn't obvious from the alt message.
+   
+   3. Consider using a comment (or several comments) to summarize how the cells of a <table> are supposed to fit together visually.
+   
+   4. If you use hexadecimal color codes (such as <div style="color: #80408080">), insert a comment indicating what the color actually is (bluish-purple).
+   
+   5. Place a comment near a JavaScript function that explains the purpose of that function.
+   
+   6. Indent your comments to help them stand out and make both the comments and the HTML or JavaScript easier to read. Don't forget to use indentation in the HTML and JavaScript itself to make it more readable, too, as we'll discuss in the next section.