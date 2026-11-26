The <h1> tags in this document define headings with the identifiers head1 and head2. The <form> section defines a form with two check boxes, one for each of the headings. When a check box is modified, the onClick method is used to call the ShowHide() function.

This function is defined within the <script> statements in the header. The function assigns the head1 and head2 variables to the objects for the headings, using the getElementById() method. Next, it assigns the showhead1 and showhead2 variables to the contents of the check boxes. Finally, the function uses the style.visibility attributes to set the visibility of the headings.

Figure 15.7 shows this example in action. In the figure, the second heading's check box has been unchecked, so only the first heading is visible.

![](bbox=[0.11, 0.41, 0.49, 0.71])

The lines that set the visibility property might look a bit strange. The ? and : characters create conditional expressions, a shorthand way of handling if statements. To review conditional expressions, see Chapter 18, “Controlling Flow with Conditions and Loops.”

FIGURE 15.7 The text hiding/showing example in action.

# Modifying Text Within a Page

Next, you can create a simple script to modify the contents of a heading within a web page. As you learned earlier in this chapter, the nodeValue property of a text node contains its actual text, and the text node for a heading is a child of that heading. Thus, the syntax to change the text of a heading with the identifier head1 would be the following:

```
var head1 = document.getElementById('head1');
head1.firstChild.nodeValue = 'New Text Here';
```