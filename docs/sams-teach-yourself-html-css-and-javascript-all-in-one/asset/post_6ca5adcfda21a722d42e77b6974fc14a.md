
### TIP
Looking for the copyright © and registered trademark ® symbols? Those codes are &copy; and &reg;, respectively.
To create an unregistered trademark ™ symbol, use &trade;.

## TABLE 5.1 Commonly Used English Language Special Characters

| Character | Numeric Code | Code Name | Description |
| :--- | :--- | :--- | :--- |
| & | &#38; | &amp; | Quotation mark |
| < | &#60; | &lt; | Less than |
| > | &#62; | &gt; | Greater than |
| ¢ | &#162; | &cent; | Cent sign |
| £ | &#163; | &pound; | Pound sterling |
| | &#166; | &brvbar; or &brkbar; | Broken vertical bar |
| § | &#167; | &sect; | Section sign |
| © | &#169; | &copy; | Copyright |
| ® | &#174; | &reg; | Registered trademark |
| ° | &#176; | &deg; | Degree sign |
| +− | &#177; | &plusmn; | Plus or minus |
| ² | &#178; | &sup2; | Superscript two |
| ³ | &#179; | &sup3; | Superscript three |
| · | &#183; | &middot; | Middle dot |
| ¼ | &#188; | &frac14; | Fraction one-fourth |
| ½ | &#189; | &frac12; | Fraction one-half |
| ¾ | &#190; | &frac34; | Fraction three-fourths |
| Æ | &#198; | &AElig; | Capital AE ligature |
| æ | &#230; | &aelig; | Small ae ligature |
| É | &#201; | &Eacute; | Accented capital E |
| é | &#233; | &eacute; | Accented small e |
| × | &#215; | &times; | Multiplication sign |
| ÷ | &#247; | &divide; | Division sign |

Although you can specify character entities by number, each symbol also has a mnemonic name that is often easier to remember.

HTML/XHTML uses a special code known as a *character entity* to represent special characters such as © and ®. Character entities are always specified starting with & and ending with ; Table 5.1 lists the most commonly used character entities, although HTML supports many more.

Table 5.1 includes codes for the angle brackets, quotation, and ampersand.
You must use those codes if you want these symbols to appear on your pages; otherwise, the web browser interprets them as HTML commands.

In Listing 5.3 and Figure 5.3, several of the symbols from Table 5.1 are shown in use.

## LISTING 5.3 Special Character Codes

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Punctuation Lines</title>
</head>

<body>
<p>
Q: What should you do when a British banker picks a fight
with you?<br />
A: &pound; some &cent;&cent; into him.
<hr />

Q: What do you call it when a judge takes part of a law
off the books?<br />
A: &sect; violence.
<hr />

Q: What did the football coach get from the locker room
vending machine in the middle of the game?<br />
A: &frac14; back at &frac12; time.
<hr />

Q: How hot did it get when the police detective interrogated
the mathematician?<br />
A: &x533;&deg;
<hr />

Q: What does a punctilious plagiarist do?<br />
A: &copy;
<hr />
</p>
</body>
</html>
```

**FIGURE 5.3**
This is how the HTML page in
Listing 5.3 looks in most web
browsers.

![](img/dc3540d1870e97001a88e6a215b15714_100_0.png)

## Aligning Text on a Page

Now that you've seen how to change the appearance of your content at the text level, it's time to take it a step further and modify the blocks of text that appear on the page. It's easy to take for granted the fact that most paragraphs are automatically aligned to the left when you're reading information on the Web. However, there certainly are situations in which you might choose to align content to the right or even the center of a page. HTML gives you the option to align a single HTML block-level element, such as text contained within a <p> or <div> tag pair. Before we get into the details of aligning block elements, however, let's briefly note how attributes work.

### Using Attributes

Attributes are used to provide additional information related to an HTML tag. Attributes are special code words used inside an HTML tag to control exactly what the tag does. They are very important in even the simplest bit of web content, so it's important that you are comfortable using them.

Attributes invoke the use of styles, classes, or IDs that are applied to particular tags. If you define a particular class or ID in a style sheet—as you learned in Chapter 3, "Understanding Cascading Style Sheets"—then you can invoke that class or ID using class="someclass" or id="someid" within the tag itself. When the browser renders the content for display, it will look to the style sheet to determine exactly how the content will appear according to the associated style definitions. Similarly, you can use the style attribute to include style information for a particular element without connecting the element to an actual style sheet. For example, when you begin a paragraph with the <p> tag, you can specify whether the text in that particular paragraph should be aligned to the left margin, the right margin, or to the center of the page by setting the style attribute. If you want to associate that particular paragraph with an existing class or ID, you set the class or id attribute.

In the following example, each paragraph could be left-aligned:

```
<p style="text-align: left;">Text goes here.</p>
<p class="leftAlignStyle">Text goes here.</p>
<p id="firstLeftAlign">Text goes here.</p>
```

In the first paragraph, the style appears directly in the style attribute. In the second paragraph, the paragraph will be left-aligned if the style sheet entry for the leftAlignStyle class includes the text-align statement. Similarly, the third paragraph will be left-aligned if the style sheet entry for the firstLeftAlign class includes the text-align statement.

In the previous example, you might have noticed the use of lowercase for tags, attributes, and styles. The exacting XHTML standard requires tags and attributes to be lowercase; the XHTML standard also requires quotation marks around attribute values.

For example, the following code will be rendered by most popular web browsers:

```
<p STYLE=TEXT-ALIGN:CENTER>
```

However, this code does not conform to XHTML standards because the tag is uppercase, the style attribute and its value (text-align:center) is uppercase, and the value isn't in quotation marks. If you want to stay compatible with the latest standards and software, you should always use the following instead:

```
<p style="text-align:center">
```

## Aligning Block-Level Elements

To align a block-level element such as <p> to the right margin without creating a separate class or ID in a style sheet, simply place style="text-align:right" inside the <p> tag at the beginning of the paragraph. Similarly, to center the element, use <p style="text-align:center">. To align a paragraph to the left, use <p style="text-align:left">.

**NOTE** Every attribute and style rule in HTML has a default value that is assumed when you don't set the attribute yourself. In the case of the text-align style rule of the <p> tag, the default value is left, so using the bare-bones <p> tag has the same effect as using <p style="text-align:left">. Learning the default values for common style rules is an important part of becoming a good web page developer.

The text-align part of the style attribute is referred to as a *style rule*, which means that it is setting a particular style aspect of an HTML element. There are many style rules you can use to carefully control the formatting of web content.

The text-align style rule is not reserved for just the `<p>` tag. In fact, you can use the `text-align` style rule with any block-level element, which includes `<h1>`, `<h2>`, the other heading tags, and the `<div>` tag, among others. The `<div>` tag is especially handy because it can encompass other block-level elements and thus enable you to control the alignment of large portions of your web content all at once. The div in the `<div>` tag is for *division*.

Listing 5.4 demonstrates the style attribute and `text-align` style rule with both the `<p>` and the `<div>` tags. The results are shown in Figure 5.4. You’ll learn many more advanced uses of the `<div>` tag in Part III.

## LISTING 5.4 The text-align Style Rule Used with the style Attribute

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Bohemia</title>
</head>

<body>
<div style="text-align:center">
<h1>Bohemia</h1>
<h2>by Dorothy Parker</h2>
</div>

<p style="text-align:left">
Misters and actors and artists and such<br />
Never know nothing, and never know much<br />
Sculptors and singers and those of their kidney<br />
Tell their affairs from Seattle to Sydney.
</p>

<p style="text-align:center">
Playwrights and poets and such horses’ necks<br />
Start off from anywhere, and up at sex<br />
Diarists, critics, and similar roe-br />
Never say nothing, and never say no.
</p>

<p style="text-align:right">
People Who Do Things exceed my endurance;<br />
God, for a man that solicits insurance!
</p>

</body>
</html>
```
