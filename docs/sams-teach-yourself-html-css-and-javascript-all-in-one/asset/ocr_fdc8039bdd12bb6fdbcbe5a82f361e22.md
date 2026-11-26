JavaScript's document.write statement, which you'll learn more about later, sends output as part of the web document. In this case, it displays the modification date of the document, as shown in Figure 4.1.

FIGURE 4.1 Using document.write to display a last modified date.

![](bbox=[0.303, 0.203, 0.818, 0.55])

In this example, we placed the script within the body of the HTML document. There are actually four different places where you might use scripts:

+   - In the body of the page—In this case, the script's output is displayed as part of the HTML document when the browser loads the page.

+   - In the header of the page between the <head> tags—Scripts in the header can't create output within the HTML document, but can be referred to by other scripts. The header is often used for functions—groups of JavaScript statements that can be used as a single unit. You will learn more about functions in Chapter 14, “Getting Started with JavaScript Programming.”

+   - Within an HTML tag, such as <body> or <form>—This is called an event handler and enables the script to work with HTML elements. When using JavaScript in event handlers, you don't need to use the <script> tag. You'll learn more about event handlers in Chapter 14.

+   - In a separate file entirely—JavaScript supports the use of files with the js extension containing scripts; these can be included by specifying a file in the <script> tag.