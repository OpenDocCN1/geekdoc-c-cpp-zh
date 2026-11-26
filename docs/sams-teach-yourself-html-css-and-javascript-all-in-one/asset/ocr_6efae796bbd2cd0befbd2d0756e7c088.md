> NOTE The DOM is not part of JavaScript or any other programming language—rather, it's an API (application programming interface) built into the browser.

# # Using window Objects

At the top of the browser object hierarchy is the window object, which represents a browser window. You've already used at least one method of the window object: method, or simply alert(), displays a message in an alert box.

There can be several window alerts at a time, each representing an open browser window. Frames are also represented by window objects. You'll learn more about windows and frames in Chapter 20, “Using Windows and Frames.”

The window object is the parent object for all the objects we will be looking at in this chapter. Figure 15.1 shows the window section of the DOM object hierarchy and a variety of its objects.

FIGURE 15.1 The window section of the DOM object hierarchy.

![](bbox=[0.303, 0.403, 0.7, 0.623])

> NOTE You've already used the document.write method to display text within a web document. The examples in earlier chapters only used a single window and document, so it was unnecessary to use window.document.write—but this longer syntax would have worked equally well.

# # Working with the document Object

The document object represents a web document or page. Web documents are displayed within browser windows, so it shouldn't surprise you to learn that the document object is a child of the window object.

Because the window object always represents the current window (the one containing the script), you can use window.document to refer to the current document. You can also simply refer to document, which automatically refers to the current window.

If multiple windows or frames are in use, there might be several window objects, each with its own document object. To use one of these document objects, you use the name of the window and the name of the document.