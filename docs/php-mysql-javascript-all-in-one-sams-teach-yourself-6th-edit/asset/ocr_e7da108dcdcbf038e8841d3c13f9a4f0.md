After you click the OK button to dismiss the alert, the browser follows the link defined in the <a> tag. Your event handler could also stop the browser from following the link, as you will learn in Chapter 9.

# Which Script Runs First?

You are not limited to a single script within a web document: one or more sets of <script> tags, external JavaScript files, and any number of event handlers can be used within a single document. With all of these scripts, you might wonder how the browser knows which to execute first. Fortunately, this is done in a logical fashion:

+   Sets of <script> tags within the <head> element of an HTML document are handled first, whether they include embedded code or refer to a JavaScript file. Because scripts in the <head> element will not create output in the web page, it’s a good place to define functions for use later.

+   Sets of <script> tags within the <body> section of the HTML document are executed after those in the <head> section, while the web page loads and displays. If there are two or more scripts in the body, they are executed in order.

+   Event handlers are executed when their events happen. For example, the onload event handler is executed when the body of a web page loads. Because the <head> section is loaded before any events, you can define functions there and use them in event handlers.

# JavaScript Syntax Rules

JavaScript is a simple syntax, but you do need to be careful to use its syntax—the rules that define how you use the language—correctly. The rest of this book covers many aspects of JavaScript syntax, but there are a few basic rules you can begin to keep in mind now, throughout the chapters in this book, and then when you are working on your own.

# Case Sensitivity

Almost everything in JavaScript is case sensitive: You cannot use lowercase and capital letters interchangeably. Here are a few general rules:

+   JavaScript keywords, such as for and if, are always lowercase.

+   Built-in objects such as Math and Date are capitalized.

+   DOM object names are usually lowercase, but their methods are often a combination of capitals and lowercase. Usually capitals are used for all but the first word, as in setAttribute and getElementById.