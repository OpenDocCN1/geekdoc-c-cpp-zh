Figure 15.2 shows the output of Listing 15.1.

![](bbox=[0.3, 0.17, 0.72, 0.43])

# FIGURE 15.2 Viewing the last modified date of a document.

> NOTE You might find that the document.lastModified property doesn't work on your web pages or returns the wrong value. The date is received from the web server, and some servers do not maintain modification dates correctly.

If you use JavaScript to display the value of this document property, you don't have to remember to update the date each time you modify the page, should you choose to expose this information to the user. (You could also use the script to always print the current date instead of the last modified date, but that would be cheating.)

> CAUTION Bear in mind that the newline character is displayed as a space by the browser, except inside a <pre> container. You will need to use the <br/> tag if you want an actual line break.

# Writing Text in a Document

The simplest document object methods are also the ones you will use most often. In fact, you've used one of them already even in the most basic examples in this book so far. The document.write method prints text as part of the HTML in a document window. An alternative statement, document.writeln, also prints text, but it also includes a newline (\n) character at the end. This is handy when you want your text to be the last thing on the line.

> NOTE You can also directly modify the text on a web page by using more advanced features of the DOM, which you'll learn about later in this chapter.

You can use these methods only within the body of the web page, so they will be executed when the page loads. You can't use these methods to add to a page that has already loaded without reloading it. You can write new content for a document, however, as the next section explains.

The document.write method can be used within a <script> tag in the body of an HTML document. You can also use it in a function, provided you include a call to the function within the body of the document, as you saw in Listing 15.1.