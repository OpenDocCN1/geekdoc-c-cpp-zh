# How to code CSS rule sets and comments

CSS code consists of rule sets that are applied to HTML elements by their selectors. This is illustrated by the six rule sets in figure 3-9. As you can see, each rule set consists of a selector, a set of braces { }, and one or more rules within the braces. Within each rule, there's the name for a property, a colon, the value or values for the property, and an ending semicolon.

Now, to give you a better idea of how CSS works, here's a quick description of the rule sets in this figure. Remember, though, that this book is about ASP.NET, not CSS, so it isn't going to try to teach you how to use the dozens of properties that CSS provides. For that, you'll need our HTML5 and CSS3 book.

The first rule set consists of seven rules. The first rule specifies the font to be used for the body of the document, and all the elements within the body inherit that font. The second rule specifies that the base font for the application should be 85% of the default font size for the user's browser. If you refer back to figure 3-4, you can see that a <p> element will be 100% of that base font size, and an h1 element will be 200% of that size.

The third rule for the body of the document sets its width to 550 pixels. Then, the fourth rule specifies no margin on the top or bottom of the body, and an automatic margin to the left and right of the body. The automatic margins are what centers the body in a browser window.

The fifth rule for the body provides 10 pixels of padding within the body. Then, the last two rules for the body say that the background color should be white and the body should have a solid border around it that's two pixels wide and blue (#0000FF). In figure 3-1, you can see the padding at the top, left, and bottom of the body, and you can see the border around it.

The second rule set is for all h1 elements. It sets the font size to 140% of the base font, the color to blue, the padding to 0, and the bottom margin to .5 cm. Since an em is a unit of measure that's roughly equal to the width of a capital M in the font that's being used, it varies based on the font size that's used for an element. In this case, that .5 cm margin provides the space after the heading that separates it from the labels and controls that follow it.

The third rule set applies to all of the label elements on the page. Here, the first rule floats the labels to the left. That means that the control that follows each label will flow to the right of it. Also, since validators become HTML span elements, they will flow to the right of the controls. Then, the second rule sets the width of each label to 10 ems. That provides the alignment for the four labels and controls without using a table.

The fourth rule set applies to all elements that have their class attributes set to "entry". That includes the drop-down list and the two text boxes below it. The three rules for this rule set provide a left and bottom margin and set the width for those controls.

The fifth rule set is for the control that has ddlMonthlyInvestment as its id attribute, which is the drop-down list. This rule sets the width of the control to 10.5 ems. But look, that control has already been formatted by the rule set for