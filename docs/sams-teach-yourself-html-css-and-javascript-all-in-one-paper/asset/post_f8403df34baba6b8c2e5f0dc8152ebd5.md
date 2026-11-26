
When you store your JavaScript in external files, it is referenced in this manner:

```
<script type="text/javascript" src="/path/to/script.js">
```

These <script> tags are typically placed between the <head></head> tag because it is not, strictly speaking, content that belongs in the <body> of the page. Instead, the <script> makes available a set of JavaScript functions or other information that the rest of the page can then use. However, you can also just encapsulate your JavaScript functions or code snippets with the <script> and place them anywhere in the page, as needed. Listing 13.1 shows an example of a JavaScript snippet placed in the <body> of an HTML document.

## LISTING 13.1 Using JavaScript to Print Some Text

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>JavaScript Example</title>
</head>
<body>
<h1>JavaScript Example</h1>
<p>This text is HTML.</p>
<script type="text/javascript">
<!-- Hide the script from old browsers
document.write("<p>This text comes from JavaScript.</p>");
// Stop hiding the script -->
</script>
</body>
</html>
```

Between the <script></script> tags is a single JavaScript command that outputs the following HTML:

```
<p>This text comes from JavaScript.</p>
```

When the browser renders this HTML page, it sees the JavaScript between the <script></script> tags, stops for a millisecond to execute the command, and then returns to rendering the output that now includes the HTML output from the JavaScript command. Figure 13.1 shows that this page appears as any other HTML page appears. It’s an HTML page, but only a small part of the HTML comes from a JavaScript command.

FIGURE 13.1 The output of a JavaScript snippet looks like any other output.

![](img/3870a92c21cd6c467f898ec70773caaf_284_0.png)

NOTE You might have noticed these two lines in Listing 13.1: `<!-- Hide the script from old browsers -->` `// Stop hiding the script -->` ... This is an HTML comment. Anything between the `<!--` start and the `-->` end will be visible in the source code, but will not be rendered by the browser. In this case, JavaScript code is surrounded by HTML comments on the off chance that your visitor is running a very old web browser or has JavaScript turned off.

## Displaying Random Content

You can use JavaScript to display something different each time a page is loaded. Maybe you have a collection of text or images that you find interesting enough to include in your pages?

I'm a sucker for a good quote. If you're like me, you might find it fun to incorporate an ever-changing quote into your web pages. To create a page with a quote that changes each time the page loads, you must first gather all your quotes together, along with their respective sources. You'll then place these quotes into a JavaScript array, which is a special type of storage unit in programming languages that is handy for holding lists of items.

After the quotes are loaded into an array, the JavaScript used to pluck out a quote at random is fairly simple. You've already seen the snippet that will print the output into your HTML page.

## LISTING 13.2 A Random-Quote Web Page

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Quotable Quotes</title>
<script type="text/javascript">
<!-- Hide the script from old browsers
function getQuote() {
    // Create the arrays
    quotes = new Array(4);
    sources = new Array(4);

    // Initialize the arrays with quotes
    quotes[0] = "When I was a boy of 14, my father was so " +
        "ignorant, but when I got to be 21, I was astonished " +
        "at how much he had learned in 7 years.";
    sources[0] = "Mark Twain";
    quotes[1] = "Everybody is ignorant. Only on different " +
        "subjects,";
    sources[1] = "Will Rogers";
    quotes[2] = "They say such nice things about people at " +
        "their funerals that it makes me sad that I'm going to " +
        "miss mine by just a few days.";
    sources[2] = "Garrison Keillor";
    quotes[3] = "What's another word for thesaurus?";
    sources[3] = "Steven Wright";

    // Get a random index into the arrays
    i = Math.floor(Math.random() * quotes.length);

    // Write out the quote as HTML
    document.write("<dl style=\"background-color: lightpink\">\n");
    document.write("<dt> + " + "<em>" + quotes[i] + "</em>" + "\n");
    document.write("<dd>" + " - " + sources[i] + "\n");
    document.write("</dl>\n");
}
// Stop hiding the script -->
</script>
</head>
<body>
<h1>Quotable Quotes</h1>
<p>Following is a random quotable quote. To see a new quote just
reload this page.</p>
<script type="text/javascript">
<!-- Hide the script from old browsers
getQuote();
// Stop hiding the script -->
</script>
</body>
</html>
```

Although this code looks kind of long, if you look carefully, you'll see that
a lot of it consists of the four quotes available for display on the page. After
you get past the length, the code itself isn't too terribly complex.

The large number of lines between the first set of <script></script> tags is creating a function called getQuote(). After a function is defined, it can be called in other places in the same page. Note that if the function existed in an external file, the function could be called from all your pages.

If you look closely at the code, you will see some lines like this:

```
// Create the arrays
```

and

```
// Initialize the arrays with quotes
```

These are code comments. The developer uses these comments to leave notes in the code so that anyone reading it has an idea of what the code is doing in that particular place. After the first comment about creating the arrays, you can see that two arrays are created—one called quotes and one called sources—each containing four elements:

```
quotes = new Array(4);
sources = new Array(4);
```

After the second comment (about initializing the arrays with quotes), four items are added to the arrays. We'll look closely at one of them, the first quote by Mark Twain:

```
quotes[0] = "When I was a boy of 14, my father was so " +
"ignorant...But when I got to be 21, I was astonished at " +
"how much he had learned in 7 years.";
sources[0] = "Mark Twain";
```

You already know that the arrays are named quotes and sources. But the variable to which values are assigned (in this instance) are called quotes[0] and sources[0]. Because quotes and sources are arrays, the items in the array will each have their own position. When using arrays, the first item in the array is not in slot #1; it is in slot #0. In other words, you begin counting at 0 instead of 1. Therefore, the text of the first quote (a value) is assigned to quotes[0] (a variable). Similarly, the text of the first source is assigned to sources[0].

Text strings are enclosed in quotation marks. However, in JavaScript, a line break indicates an end of a command, such that the following would cause problems in the code:

```
quotes[0] = "When I was a boy of 14, my father was so
ignorant...but when I got to be 21, I was astonished at
how much he had learned in 7 years.";
```

Therefore, you see that the string is built as a series of strings enclosed in quotation marks, with a plus sign (+) connecting the strings.

The next chunk of code definitely looks the most like programming; this line gets a random number:

```
i = Math.floor(Math.random() * quotes.length);
```

But you can't just pick any random number because the purpose of the random number is to determine which of the quotes and sources should be printed—and there are only four quotes. So, this line of JavaScript does the following:

- Uses Math.random() to get a random number between 0 and 1. For example, 0.5482749 might be a result of Math.random().
- Multiplies the random number by the length of the quotes array, which is currently 4; the length of the array is the number of elements in the array. If the random number is 0.5482749 (as shown previously), multiplying that by 4 results in 2.1930996.
- Uses Math.floor() to round the result down to the nearest whole number. In other words, 2.1930996 turns into 2.
- Assigns the variable i a value of 2.

The rest of the function should look familiar, with a few exceptions. First, as you learned earlier in this chapter, document.write() is used to write HTML, which is then rendered by the browser. Next, the strings are separated to make it clear when something needs to be handled differently, such as escaping the quotation marks with a backslash when they should be printed literally (") or when the value of a variable is substituted. The actual quote and source that is printed is the one that matches quotes[i] and sources[i], where i is the number determined by the mathematical functions shown previously.

But the act of simply writing the function doesn't mean that any output will be created. Further on in the HTML, you can see getQuote(); between two <script></script> tags; that is how the function is called. Whenever that function call is made, that is where the output of the function will be placed. In this example, the output displays below a paragraph that introduces the quotation.

Figure 13.2 shows the Quotable Quotes page as it appears when loaded in a web browser. When the page reloads, there is a one in four chance a different quote displays—it is random, after all!
