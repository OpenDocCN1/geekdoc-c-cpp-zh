
![](img/dc3540d1870e97001a88e6a215b15714_103_0.png)

FIGURE 5.4
The results of using the text alignment in Listing 5.4.

The use of `<div style="text-align:center">` ensures that the content area, including the two headings, are centered. However, the text alignment of the individual paragraphs within the `<div>` override the setting and ensure that the text of the first paragraph is left-aligned, the second paragraph is centered, and the third paragraph is right-aligned.

## The Three Types of HTML Lists

For clarity, it's often useful to present information on a web page as a list of items. There are three basic types of HTML lists. All three are shown in Figure 5.5, and Listing 5.5 reveals the HTML used to construct them.

- Ordered list—An indented list that has numbers or letters before each list item. The ordered list begins with the `<ol>` tag and ends with a closing `</ol>` tag. List items are enclosed in the `<li></li>` tag pair, and line breaks appear automatically at each opening `<li>` tag. The entire list is indented.

- Unordered list—An indented list that has a bullet or other symbol before each item. The unordered list begins with the `<ul>` tag and closes with `</ul>`. Like the ordered list, its list items are enclosed in the `<li></li>` tag pair. A line break and symbol appear at each opening `<li>` tag, and the entire list is indented.

- Definition list—A list of terms and their meanings. This type of list, which has no special number, letter, or symbol before each item, begins with `<dl>` and ends with `</dl>`. The `<dt></dt>` tag pair encloses each term and the `<dd></dd>` tag pair encloses each definition. Line breaks and indentations appear automatically.

## LISTING 5.5 Unordered Lists, Ordered Lists, and Definition Lists

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>How to Be Proper</title>
</head>
<body>
<h1>How to Be Proper</h1>
<h2>Basic Etiquette for a Gentlemen Greeting a Lady Acquaintance</h2>
<ul>
<li>Wait for her acknowledging bow before tipping your hat.</li>
<li>Use the hand farthest from her to raise the hat.</li>
<li>Walk with her if she expresses a wish to converse; Never
make a lady stand talking in the street.</li>
<li>When walking, the lady must always have the wall.</li>
</ul>
<h2>Recourse for a Lady Toward Unpleasant Men Who Persist in Bowing</h2>
<ol>
<li>A simple stare of incivility should suffice in most instances.</li>
<li>A cold bow discourages familiarity without offering insult.</li>
<li>As a last resort: "Sir, I have not the honour of your
acquaintance."</li>
</ol>
<h2>Proper Address of Royalty</h2>
<dl>
<dt>Your Majesty</dt>
<dd>To the king or queen.</dd>
<dt>Your Royal Highness</dt>
<dd>To the monarch's spouse, children, and siblings.</dd>
<dt>Your Highness</dt>
<dd>To nephews, nieces, and cousins of the sovereign.</dd>
</dl>
</body>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_105_0.png)

### FIGURE 5.5

The three basic types of HTML lists.

### NOTE

Remember that different web browsers can display web content quite differently. The HTML standard doesn't specify exactly how web browsers should format lists, so users with older web browsers might not see exactly the same indentation you see. You can use CSS to gain precise control over list items, which you will learn about later in this chapter.

## Placing Lists Within Lists

Although definition lists are officially supposed to be used for defining terms, many web page authors use them any way they'd like to see some indentation. In practice, you can indent any text simply by putting `<dd></dd>` at the beginning of it and `</dd></dt>` at the end and skipping over the `</dt><dt>` tag pair. However, a better approach to indenting text is to use the `<blockquote></blockquote>` tag pair, which indents content without the presumption of a definition and allows for much more clear styling. With one set of attributes, you can set the width, height, background color, border type and color of your element area, and other visual effects.

### NOTE

Nesting refers to a tag that appears entirely within another tag. Nested tags are also referred to as child tags of the (parent) tag that contains them. It is a common (but not required) coding practice to indent nested tags so that you can easily see their relationship to the parent tag.

Because of the level of control over the display of your items that you have when using CSS, there is no need to use nested lists to achieve the visual appearance of indentation. Reserve your use of nested lists for when the content warrants it. In other words, use nested lists to show a hierarchy of information, such as in Listing 5.6.

Ordered and unordered lists can be nested inside one another, down to as many levels as you want. In Listing 5.6, a complex indented outline is constructed from several unordered lists. You'll notice in Figure 5.6 that Firefox automatically uses a different type of bullet for each of the first three levels of indentation, making the list very easy to read. This is common in modern browsers.

## LISTING 5.6 Using Lists to Build Outlines

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Vertebrates</title>
</head>

<body>
<h1>Vertebrates</h1>
<ul>
<li><span style="font-weight:bold">Fish</span></li>
<ul>
<li>Barracuda</li>
<li>Kissing Gourami</li>
<li>Mummichog</li>
</ul>
<li><span style="font-weight:bold">Amphibians</span></li>
<ul>
<li>Mura</li>
<ul>
<li>Goliath Frog</li>
<li>Poison Dart Frog</li>
<li>Purple Frog</li>
</ul>
<li>Caudata</li>
<ul>
<li>Hellbender</li>
<li>Mudpuppy</li>
</ul>
</ul>
<li><span style="font-weight:bold">Reptiles</span></li>
<ul>
<li>Nile Crocodile</li>
<li>King Cobra</li>
<li>Common Snapping Turtle</li>
</ul>
</ul>
</body>
</html>
```

As shown in Figure 5.6, a web browser will normally use a solid disc for the first-level bullet, a hollow circle for the second-level bullet, and a solid square for all deeper levels. However, you can explicitly choose which type of bullet to use for any level by using `<ul style="list-style-type:disc">`, `<ul style="list-style-type:circle">`, or `<ul style="list-style-type:square">` instead of `<ul>`.

![](img/dc3540d1870e97001a88e6a215b15714_107_0.png)

FIGURE 5.6 In Firefox, multilevel unordered lists are neatly indented and bulleted for improved readability.

You can even change the bullet for any single point within an unordered list by using the list-style-type style rule in the `<li>` tag. For example, the following codes displays a hollow circle in front of the words extra and super and a solid square in front of the word special:

```
<ul style="list-style-type:circle">
<li>extra</li>
<li>super</li>
<li style="list-style-type:square">special</li>
</ul>
```

The list-style-type style rule also works with ordered lists, but instead of choosing a type of bullet, you choose the type of numbers or letters to place in front of each item. Listing 5.7 shows how to use Roman numerals (list-style-type:upper-roman), capital letters (list-style-type:upper-alpha), lowercase letters (list-style-type:lower-alpha), and ordinary numbers in a multilevel list. Figure 5.7 shows the resulting outline, which is nicely formatted.

Although Listing 5.7 uses the list-style-type style rule only with the `<ol>` tag, you can also use it if specific `<li>` tags within a list (although it's hard to imagine a situation in which you would want to do this). You can also explicitly specify ordinary numbering with list-style-type:decimal, and you can make lowercase Roman numerals with list-style-type:lower-roman.

## LISTING 5.7 Using the list-style-type Style Rule with the style Attribute in Multilevel Lists

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Advice from the Golf Guru</title>
</head>
<body>
<h1>How to Win at Golf</h1>
<ol style="list-style-type:upper-roman">
<li>Training
<ol>
<li>Mental prep
<ol style="list-style-type:upper-alpha">
<li style="list-style-type:disc">Watch golf on TV religiously</li>
<li>Get that computer game with Tiger whatsisname</li>
<li>Rent "personal victory" subliminal tapes</li>
</ol>
</li>
<li>Equipment
<ol style="list-style-type:upper-alpha">
<li>Make sure your putter has a pro autograph on it</li>
<li>Pick up a bargain bag of tees-n-balls at Costco</li>
</ol>
</li>
<li>Diet
<ol style="list-style-type:upper-alpha">
<li>Avoid junk food
<ol style="list-style-type:lower-alpha">
<li>No hotdogs</li>
</ol>
</li>
<li>Drink wine and mixed drinks only, no beer</li>
</ol>
</li>
</ol>
</li>
</ol>
```
