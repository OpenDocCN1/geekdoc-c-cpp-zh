
## How to code CSS rule sets and comments

CSS code consists of _rule sets_ that are applied to HTML elements by their selectors. This is illustrated by the six rule sets in figure 3-9. As you can see, each rule set consists of a selector, a set of braces { }, and one or more _rules_ within the braces. Within each rule, there’s the name for a _property_, a colon, the value or values for the property, and an ending semicolon.

Now, to give you a better idea of how CSS works, here’s a quick description of the rule sets in this figure. Remember, though, that this book is about ASP.NET, not CSS, so it isn’t going to try to teach you how to use the dozens of properties that CSS provides. For that, you’ll need our HTML5 and CSS3 book.

The first rule set consists of seven rules. The first rule specifies the font to be used for the body of the document, and all the elements within the body inherit that font. The second rule specifies that the base font for the application should be 85% of the default font size for the user’s browser. If you refer back to figure 3-4, you can see that a <p> element will be 100% of that base font size, and an h1 element will be 200% of that size.

The third rule for the body of the document sets its width to 550 pixels. Then, the fourth rule specifies no margin on the top or bottom of the body, and an automatic margin to the left and right of the body. The automatic margins are what centers the body in a browser window.

The fifth rule for the body provides 10 pixels of padding within the body. Then, the last two rules for the body say that the background color should be white and the body should have a solid border around it that’s two pixels wide. In figure 3-1, you can see the padding at the top, left, and bottom of the body, and you can see the border around it.

The second rule set is for all h1 elements. It sets the font size to 140% of the base font, the padding to 0, and the bottom margin to .5 em. Since an _em_ is a unit of measure that’s roughly equal to the width of a capital M in the font that’s being used, it varies based on the font size that’s used for an element. In this case, that .5 em margin provides the space after the heading that separates it from the labels and controls that follow it.

The third rule set applies to all of the label elements on the page. Here, the first rule floats the labels to the left. That means that the control that follows each label will flow to the right of it. Also, since validators become HTML span elements, they will flow to the right of the controls. Then, the second rule sets the width of each label to 10 ems. That provides the alignment for the four labels and controls without using a table.

The fourth rule set applies to all elements that have their class attributes set to “entry”. That includes the drop-down list and the two text boxes. The rules in this rule set provide a left and bottom margin and set the width for those controls.

The fifth rule set is for the control that has ddlMonthlyInvestment as its id attribute, which is the drop-down list. This rule set sets the width of the control to 10.5 ems. But the rule set for the “entry” class has already been applied to that control and set its width to 10 ems. However, since an id selector is more specific than a class selector, the second rule overrides the first and sets the width to 10.5 ems.

### Some of the styles in the external style sheet in figure 3-3

```
/* The styles for the elements */
body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 85%;
    width: 550px;
    margin: 0 auto;
    padding: 10px;
    background-color: white;
    border: 2px solid;
}
h1 {
    font-size: 140%;
    padding: 0;
    margin-bottom: .5em;
}
label {
    float: left;
    width: 10em;
}

/* the styles for classes */
.entry {
    margin-left: 1em;
    margin-bottom: .5em;
    width: 10em;
}

/* The styles for the server controls */
#ddlMonthlyInvestment {
    width: 10.5em;
}
#lblFutureValue {
    font-weight: bold;
    margin-left: 1em;
}
```

### Description

- A CSS rule set consists of a selector and one or more rules within braces.
- A CSS selector consists of the identifiers that are coded at the beginning of the rule set. If more than one selector is coded for a rule set, the selectors are separated by commas.
- A CSS rule consists of a property, a colon, a value, and a semicolon. Although the semicolon for the last declaration in a block is optional, it’s a best practice to code it.
- To make your code easier to read, you can use spaces, indentation, and blank lines within a rule set.
- CSS comments begin with the characters /* and end with the characters */. A CSS comment can be coded on a single line, or it can span multiple lines.

The last rule set is for the control with lblFutureValue as its id. That's the label control that is used to display the Future Value result when the user clicks the Calculate button. This rule set provides a left margin for the label and sets the text in the label to bold.

## How to ensure cross-browser compatibility

If you want your web application to be used by as many visitors as possible, you need to make sure that your web pages are compatible with as many browsers as possible. That's known as cross-browser compatibility. That means you should test your applications on as many browsers as possible, including the five browsers summarized in figure 3-10. This table shows the variance in the levels of HTML5 compatibility for these browsers, which is significant.

Today, all modern browsers support the HTML5 semantic elements, so you shouldn't have any problems with those browsers. It's the older browsers that you may need to be concerned about, especially IE8 because it still represents a small portion of the market. That's why this figure presents a workaround for making your applications work with older browsers.

This workaround is a JavaScript shiv that ensures that the HTML5 elements will work with older browsers. To implement it, you code the first script element shown in this figure within the head element for a page. This shiv loads a JavaScript file into the web page that provides HTML5 compatibility for older browsers.

While you're learning, you won't need to test your web pages on old browsers. That's why the HTML5 shiv isn't used by any of the applications in this book. For production applications, though, you usually do need to provide for compatibility with older browsers. This is particularly true if you need to support IE, as even the newer versions of IE don't support the HTML5 main element.

For this book, you should test all of your applications on Internet Explorer as well as one other browser, like Chrome or Firefox. That will be an adequate test of browser compatibility. In contrast, you should test production applications on all five of the browsers, including the older versions of these browsers that are still in use.

Just so you're aware of it, this figure also shows how to use the normalize.css style sheet to fix minor differences between browsers. To do that, you download the style sheet and include it as the first style sheet for all of your web pages. In this book, though, it isn't used for any of the applications so you might see some occasional variations between browsers. In that case, you may want to try using this style sheet to see whether it resolves the variations.

### The current browsers and their HTML5 ratings (perfect score is 555)

| Browser | Release | HTML5 Test Rating |
|---|---|---|
| Google Chrome | 51 | 521 |
| Opera | 31 | 525 |
| Mozilla Firefox | 40 | 467 |
| Apple Safari | 9 | 400 |
| Internet Explorer | Edge | 402 |

### The website for these ratings

http://www.html5test.com

### The code that includes the JavaScript shiv for HTML5 compatibility

```
<script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script>
```

### What the HTML5 shiv does

- This JavaScript shiv (or shim) forces older browsers, like Internet Explorer 8, to recognize the HTML5 semantic elements and lets you apply CSS to these elements.
- The effect of the shiv is to add the HTML5 semantic elements to the DOM in the browser and also to add a CSS rule set that tells the browser to treat the HTML5 elements as block elements instead of inline elements.

### The URL for downloading the normalize.css style sheet

http://necolas.github.io/normalize.css

### What the normalize.css style sheet does

- Normalize.css is a style sheet that makes minor adjustments to browser defaults so all browsers render HTML elements the same way.
- For instance, the normalize.css style sheet sets the margins for the body of the document to zero so there's no space between the body and the edge of the browser window. The normalize.css style sheet also sets the default font family for the document to sans-serif.

### Description

- Today, there are still differences in the way that different browsers handle HTML and CSS. As a developer, though, you want your web pages to work on as many different web browsers as possible. This is called cross-browser compatibility.
- At this writing, you still need to provide workarounds for IE8, but you shouldn't need to provide for other old browsers. However, you do need to provide for the main element in all current versions of IE. Eventually, all browsers will support HTML5 and CSS3 so the workarounds won't be necessary.
- To provide cross-browser compatibility, you can use the HTML5 shiv and the normalize.css style sheet. However, neither are used in the applications for this book.
