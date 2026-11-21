
## How to add the attributes for the WAI-ARIA accessibility standards

The accessibility of a web site refers to the qualities that make it accessible to as many users as possible, especially disabled users. For instance, visually-impaired users may not be able to read text that’s in images, so you need to provide other alternatives for them. Similarly, users with motor disabilities may not be able to use the mouse, so you need to make sure that all of the content and features of your web site can be accessed through the keyboard.

To a large extent, this means that you should develop your applications so the content of your web site is still usable if images aren’t used and the mouse and JavaScript are disabled. A side benefit of doing that is that your site will also be more accessible to search engines, which rely primarily on the text portions of your pages.

Beyond that, you can adhere to the WAI-ARIA specification for the World Wide Web Consortium (W3C), which makes rich Internet applications even more accessible to the disabled. As figure 3-12 shows, Visual Studio 2012 provides IntelliSense features that support these recommendations. Here, the first example shows how IntelliSense lists the WAI-ARIA values for the role attribute that tells a user what role an HTML element plays on the form. The second example shows how IntelliSense lists the ARIA attributes for an HTML element.

Because this is a book on ASP.NET, not accessibility, these features aren’t shown in the applications for this book. For most professional web sites, though, you should provide a high level of accessibility. To help you learn more about accessibility, this figure lists three sources of information.

### IntelliSense with a list of WAI-ARIA values for the role attribute

![](img/5851b0288f4f8850a77a096ee3768af3_122_0.png)

### IntelliSense with a list of ARIA attributes for an HTML element

![](img/5851b0288f4f8850a77a096ee3768af3_122_1.png)

### Types of disabilities

- Visual
- Hearing
- Motor
- Cognitive

### Information sources

- The WebAIM web site provides a good starting point for learning about accessibility at http://www.webaim.org.
- The World Wide Web Consortium (W3C) provides a full set of accessibility guidelines at http://www.w3.org/TR/WCAG.
- W3C also provides a specification called WAI-ARIA (Web Accessibility Initiative—Accessible Rich Internet Applications) that shows how to make rich internet applications more accessible to the disabled at http://www.w3.org/TR/wai-aria.

### Description

- Accessibility refers to the qualities that make a web site accessible to users, especially disabled users.
- The IntelliSense for Visual Studio 2012 supports the WAI-ARIA attributes for accessibility.

## Visual Studio features for working with CSS

Next, you'll learn how to use the Visual Studio features for working with CSS. Some of these are especially useful if you don't have much experience with CSS.

### How to create and edit an external style sheet

Figure 3-13 starts by showing how to create an external style sheet that is added to the project folder. Then, if you haven't already done so, you can add a link element to the head section of the HTML that points to the external style sheet. To do that, you can use one of the techniques in figure 3-7 or just enter the link element into the aspx source code.

To enter and edit rule sets in the external style sheet, you first open it in the Editor window. Then, you can go to work. As you work, IntelliSense will help you by listing properties, values, and snippets. In this figure, for example, IntelliSense shows the options that make it easy to select the solid value for the second parameter in the rule for the border property.

As you enter the selector for a rule set, you may realize that you haven't set up the id or class attribute that you need for a style. Or, you may not remember the id or class attribute that you used. In either case, you can switch to the aspx code for the form and add the attribute or get the information that you need.

To see the changes that your CSS has made to a page, you can switch to Design view for the page or pages that your CSS affects. If Design view doesn't clearly show the changes that you made, you can test the form in one or more browsers. That's the sure way to know how your CSS is working.

As you work with styles, you may want to add comments or you may want to comment out one or more rules sets or rules. To do that, you can use the techniques in this figure. This makes working with comments much easier, and the keystrokes work the same with HTML code.

Visual Studio 2012 also provides hierarchical indentation if you code relational selectors, like parent, child, and sibling selectors. If, for example, you provide a rule set for nav elements followed by a rule set for ul elements that are children of nav elements, the second rule set will be indented to show this hierarchical structure. For the applications in this book, though, relational selectors aren't needed so you won't see this indentation.

If you want to see a summary of the selectors for the rule sets you've created, you can open the CSS Outline window as shown in this figure. Then, you can expand the Elements, Classes, and Element IDs groups to see the selectors for the styles in your style sheet. If you click on one of the selectors, the insertion point will jump to the selector for that rule set in the style sheet.

If your CSS skills are strong, this may be all you need to know to create effective style sheets. Otherwise, the Visual Studio features that are presented next are likely to be useful.

### An external style sheet in Visual Studio

![](img/5851b0288f4f8850a77a096ee3768af3_124_0.png)

### How to create an external style sheet

- Right-click on the project in the Solution Explorer. Then, choose the Add➤Style Sheet command, type the name for the new style sheet, and click OK.

### How to enter and edit the styles for an external style sheet

- Open the style sheet in the Editor, and enter the styles into the style sheet.
- If necessary, modify the aspx code so it provides the ids and class names that you need for the selectors in the style sheet.
- After you enter a rule set or a series of rule sets, switch to Design view to see whether the styles are working the way you want them to. Or, test the form in a browser.

### How to comment out and uncomment one or more rules

- Press Ctrl+K, Ctrl+C to comment out selected rules, or Ctrl+K, Ctrl+U to uncomment them. Or, click the Comment or Uncomment button in the Style Sheet toolbar.

### How to use the CSS Outline window

- Use the VIEW➤Other Windows➤Document Outline command to open this window. Then, to navigate to a rule set in the style sheet, click on its selector in this window.

### Description

- If you know how to use CSS, the easiest way to develop a style sheet is to enter and edit the code in the Style Sheet editor.
- As you enter CSS code, Visual Studio provides IntelliSense and snippets, including support for CSS3 and vendor-specific properties (like -moz- and -webkit- properties).
- By default, if you use relational selectors like parent, child, and sibling selectors, Visual Studio displays the rule sets with hierarchical indentation.

## How to use Visual Studio to create and modify styles

To simplify the task of creating style rules, you can use the New Style dialog box shown in figure 3-14. To access it, you can use either of the techniques in this figure shown. Then, you can select an element, id, or class from the Selector drop-down list that will be used as the selector for the rule set. You can choose Existing Style Sheet from the Define In drop-down list. And you can browse to the style sheet you want to use by clicking the Browse button. In this example, the rule set will be added to an external style sheet named Styles.css.

At that point, you can set the rules for the rule set. To help you do that, the New Style dialog box provides a list of style categories. Then, when you click on a category, the controls in the dialog box change so it’s easy for you to apply all of the rules in that category. For instance, the dialog box in this figure shows the properties in the Box category, which include the padding and margin properties. Here, the padding has been set to 10 pixels for all four sides of the body, the top and bottom margins have been set to 0 pixels, the right margin has been set to “auto”, and the left margin is being set to auto.

As you select style properties, a preview of the style is shown at the bottom of the dialog box. Here, you can see that the body has a border around it, which was set in the Border category. Although this illustration doesn’t show the padding and margin settings, the Description area below the preview lists all of the rules in the rule set. When you’ve set all the properties for a rule set, you can click the OK button to create it.

Modifying a style is similar, except that you access the Modify Style dialog box in the way that’s shown in this figure and the controls at the top of the New Style dialog box aren’t in the Modify Style dialog box. In that dialog box, though, you select a category and use the controls to set any of the properties in that category, just as you do in the Add Style dialog box.

If your CSS skills aren’t that strong, the New Style and Modify Style dialog boxes make it easier to enter and edit the styles for a selector. By clicking the categories, you can see all of the properties that can be applied to a selection so you don’t have to remember them. Then, you can use the controls for each property to set values that are valid. Although this may take longer than entering rules from memory, it makes creating and modifying styles relatively foolproof.
