# How to use the Page Inspector

When you test an application, you of course test to make sure all of the C# code and all of the operations work correctly. But you also test to make sure that the pages are formatted correctly in all browsers. If they aren't, you need to fix the HTML or CSS code so they are.

To help you fix problems like that, ASP.NET provides the Page Inspector that shown in figure 5-4. When you run an application in the Page Inspector, the pages are rendered within Visual Studio, and you can actually test the application there. But whenever you want to inspect the aspx, HTML, and CSS code for a control, you can click on the Inspector button and then move the mouse pointer over the control.

This is illustrated by the example in this figure. Here, the ListBox control is highlighted after the user has added one item to the cart. Then, in the HTML window below the Cart page, you can see the HTML that has been generated for the list box: one select element that contains one option element. In the CSS window, you can see the CSS that has been applied to the list box. And in the window to the right of the Cart page, you can see the aspx code for the list box. Since the related code is highlighted in the HTML and aspx windows, it's easy to see the relationships between the aspx and HTML code.

One of the best uses for the Page Inspector is to see the HTML that's generated for a server control. That's easier than running the application in the browser and viewing the source code there. In the case of the list box, for example, you may decide that you want to add margins or padding to the items that it contains by applying CSS to its option elements.

To make the Page Inspector especially useful, you can add and modify code while the Page Inspector is running and see the changes right away. If, for example, you add a style to the style sheet for a page, the change will be shown in the Page Inspector right away. You can also check or uncheck boxes in the CSS window to see the effect of turning a style on or off.

The best way to master the Page Inspector is to experiment with it. You may also want to search for one of the several training videos that show how to use it on the Internet. Although you won't need to use the Page Inspector often, it occasionally comes in handy.