```
/* The W3C Core Styles, Copyright © 1998 W3C (mit, inria, Keio). All
Rights Reserved. W3C liability, trademark, document use and software
licensing rules apply. See
http://www.w3.org/Consortium/Legal/ipr-notice.html

This is a modified version of the Oldstyle style sheet available
at http://www.w3.org/StyleSheets/Core/
A list of modifications made to the original Oldstyle style sheet is
at http://www.maths.duq.edu/~jackson/webtech/OldstyleMods.txt */ Elements */
```

```
body {
    background-color: #fffff5;
    font-family: "Verdana", "Myriad Web", "Syntax", sans-serif;
    font-size-adjust: .58;
    margin: 1.5em 5%;
}
p {
    margin-top: .75em;
    margin-bottom: .75em;
}
h1 {
    font-family: "Georgia", "Minion Web", "Palatino",
        "Book Antiqua", "Utopia", "Times New Roman",
        serif;
    font-size-adjust: .4;
    font-size: 2.0em;
    font-weight: 600;
    color: #000;
}
hr {
    height: 1px;
    background-color: #999;
    border-style: none;
}
```

# FIGURE 3.36 Style rules for nonanchor elements.

The style sheet rules we create will all be stored in a file named style.css. Each of the HTML documents for the application will be modified to include this style sheet file using markup such as

```
<link rel="stylesheet" href="style.css" type="text/css" />
```

in the head element of the document. Note that the relative URL used in the href attribute assumes that the HTML files and style.css file all reside within the same directory.

Figure 3.36 shows the first portion of the style.css file. The four rules shown each have a selector string that is a type selector. The first rule states that the background color of the body will be slightly off-white (recall that white is #ffffff). The default font family (unless overridden by another element) will be Verdana or, if Verdana is not available to the browser, one of three other font families listed (the final option is the generic sans-serif