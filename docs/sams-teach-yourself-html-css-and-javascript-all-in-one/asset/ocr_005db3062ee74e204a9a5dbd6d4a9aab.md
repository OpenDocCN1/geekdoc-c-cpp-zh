# LISTING 13.2 Continued

```
<script type="text/javascript">
<!-- Hide the script from old browsers
function getQuote() {
  // Create the arrays
  quotes = new Array(4);
  sources = new Array(4);

  // Initialize the arrays with quotes
  quotes[0] = "When I was a boy of 14, my father was so " +
  "ignorant...but when I got to be 21, I was astonished " +
  "at how much he had learned in 7 years.";
  sources[0] = "Mark Twain";
  quotes[1] = "Everybody is ignorant. Only on different " +
  "subjects.";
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
  document.write("<dt>\" + \"<em>\" + quotes[i] + \"</em>\n");
  document.write("<dd>\" + \" \" + sources[i] + \"\n");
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

Although this code looks kind of long, if you look carefully, you'll see that a lot of it consists of the four quotes available for display on the page. After you get past the length, the code itself isn't too terribly complex.