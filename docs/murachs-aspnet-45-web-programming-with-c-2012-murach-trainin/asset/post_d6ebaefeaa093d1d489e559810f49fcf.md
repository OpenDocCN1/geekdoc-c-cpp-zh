
## How to use the Manage Styles window

Figure 3-17 shows how to use the Manage Styles window. This window is useful when you want to move a rule set from one style sheet to another. To do that, you just drag and drop the rule set.

In the example in this figure, you can see the styles in the external style sheet named Styles.css. You can also see one style in the Current Page style sheet, which is the embedded style sheet for the page. Then, to move the style from the embedded style sheet to the external style sheet, you drag it to Styles.css and drop it there. That doesn't remove the style element in the head section of the HTML, but it does leave that element empty.

You can also use this window to change the sequence of rule sets within a style sheet by dragging and dropping them. But before you can do that, you need to use the Options list to set the display to Categorize by Order.

## The Manage Styles window

![](img/5851b0288f4f8850a77a096ee3768af3_132_0.png)

## How to display the Manage Styles window

- In any of the Designer views, use the View > Manage Styles command.

## How to use the Manage Styles window

- To move a style from one style sheet to another, drag and drop it on the style sheet name or “Current Page”.
- To change the order of the styles in the style sheet, select Categorize by Order from the drop-down Options list in the Manage Styles toolbar. Then, drag and drop a style in its new location.
- To display the properties of a style in the Manage Styles window, point to it.
- To show the preview for a style, select it in the Manage Styles window. If the preview isn’t displayed, select Display Selected Style Preview from the drop-down Options list.

## Description

- The Manage Styles window provides a convenient way to move the styles used by a page from one style sheet to another. That includes the styles in both embedded and external style sheets.
- All styles in an external style sheet appear under the name of that style sheet.
- All styles in an embedded style sheet appear under the Current Page heading, but only when a control that uses an embedded style is selected in the Designer.

Figure 3-17 How to use the Manage Styles window to work with styles

## Perspective

Now that you've completed this chapter, you know the right way to use HTML and CSS in a Web Forms application. That means using HTML for the content and structure of a page and using CSS in an external style sheet for all of the formatting. That separates the content and structure of each page from its formatting. And that makes it easier to create and maintain a web page.

Because this book is about ASP.NET programming, not HTML and CSS, this book has presented only what you need to know about HTML and CSS for this book. As you will see, all of the applications in this book use simple HTML and CSS, and the programming is the same whether the formatting is simple or complex.

Of course, there's a lot more to HTML and CSS than what's presented in this chapter. So if you want to learn more, we recommend Murach's HTML5 and CSS3. Its first six chapters are a crash course in the HTML5 and CSS3 skills that every web developer should have, and those skills will help you get the most from the Visual Studio features for working with HTML and CSS. After you read those chapters, our HTML5 and CSS3 book becomes your best on-the-job reference.

## Terms

| Term | Definition |
| --- | --- |
| CSS (Cascading Style Sheets) | external style sheet |
| HTML document | attach a style sheet |
| HTML element | embedded styles |
| tag | inline style |
| start tag | CSS selector |
| attribute | element (or type) selector |
| content (HTML) | class selector |
| end tag | id selector |
| self-closing tag | rule set |
| comment | style rule |
| comment out | rule |
| character entity | property |
| block element | em |
| inline element | cross-browser compatibility |
| HTML5 semantic elements | JavaScript shiv |
| HTML5 semantics | snippet |
| SEO (search engine optimization) | accessibility |
| style sheet | hierarchical indentation |

## Summary

- A best practice today is to use HTML for the content and structure of a web page and CSS for formatting the page. To do that, you use external style sheets to provide the CSS for your pages.
- To attach an external style sheet to a web page, you code a link element in the head section of the HTML document for the page. That element points to the location of the style sheet.
- By default, block elements in HTML are displayed on their own lines in browsers. In contrast, inline elements flow into the spaces above them and don’t start new lines.
- The HTML5 semantic elements include the header, section, nav, aside, and footer elements. Using them makes it easier to apply CSS and also improves SEO (search engine optimization) in some search engines.
- Now that the HTML5 semantic elements are available, a div element should only be used when there isn’t an appropriate semantic element for the purpose.
- ASP.NET generates span elements for validators as well as label controls. These are inline elements that usually flow to the right of preceding inline elements.
- Embedded styles are coded in a style element in the head section of an HTML document, which provides some separation between HTML elements and their styles. But inline styles are coded as attributes in the HTML elements themselves.
- The basic CSS selectors are type (or element) selectors, class selectors, and id selectors. Those are the ones that are used in the applications for this book.
- When you use CSS, you need to understand the order in which styles override other styles. For instance, more specific styles override less specific styles, and the last style that’s applied overrides previous styles.
- A CSS rule set consists of one or more rules, and each rule consists of a property name and values. In ASP.NET, rule sets are referred to as style rules.
- To assure cross-browser compatibility, you need to test your web applications in all of the browsers that are likely to access your application.
- To make sure the HTML5 semantic elements work in older browsers, you need to add a script element for a JavaScript shiv to the head section of the HTML document. You also need to provide a CSS rule set that sets the semantic elements to block elements.
- Visual Studio provides features for working with HTML that include IntelliSense, snippets, and support for the WAI-ARIA accessibility specification.
- Visual Studio provides features for working with CSS that include IntelliSense, snippets, and the Apply Styles, CSS Properties, and Manage Styles windows.

## Exercise 3-1 Develop the Future Value application with an external style sheet

In this exercise, you'll develop the Future Value application with an external style sheet used for all formatting. This will make you work with HTML and CSS.

### Open the Future Value web site and convert it to IIS Express

- 1. Open the Ex03FutureValue web site in the c:\aspnet45\cs folder. It already contains a web form named Default.aspx, a code-behind file for the form that's just like the one in chapter 2, and a folder named Images that contains an image file named MurachLogo.jpg.
- 2. Use the procedure in figure 2-6 of the last chapter to convert this web site to IIS Express.
- 3. Open the Default.aspx file and note that the form already contains the labels and controls needed by the Future Value application, but it doesn't contain an HTML table for layout and it doesn't contain any styling information.
- 4. View the form in Design view to see that the labels and controls flow to the right of the elements that precede them. This is because the labels and controls are inline elements and ASP.NET uses flow layout by default.
- 5. Run the application in a browser and click on the buttons to see that the application works, even though the formatting is a mess.

### Begin styling the form

- 6. Put a br element (<br />) after the drop-down list, each text box, and the label server control (not the HTML label elements). Then, view the form to see that each label starts on a new line followed by its control.
- 7. Set the CssClass attributes for the drop-down list and the text boxes to “entry”.

### Create and attach an external style sheet

- 8. Using figure 3-13 as a guide, add a style sheet to the project named Styles.css, and add the rule set for the body selector that’s shown in 3-3. If an option like Helvetica isn’t available through IntelliSense, type it in. For the background color use “white”, and for the border color use “blue”.
- 9. Using figure 3-7 as a guide, drag the style sheet from the Solution Explorer and drop it into the head section of the HTML for the form. That should generate a link element that attaches the style sheet to the form. Then, run the form to make sure that the style sheet has been attached properly and the form is centered in the browser with a blue border around it.
- 10. Using figure 3-14 as a guide, use the New Style dialog box to add the h1 rule set in figure 3-3. To do that, you need to use the Font and Box categories. Then, note the changes in Design view.
