# # CHAPTER 20
# Using Windows and Frames

Now that you've gotten your feet wet with basic JavaScript functionality, let's return to some specific aspects of the Document Object Model (DOM). In this chapter, you'll learn more about some of the most useful objects in the DOM—browser windows and frames—and how JavaScript can interact with them.

# ## Controlling Windows with Objects

In Chapter 15, “Working with the Document Object Model (DOM),” you learned that you can use DOM objects to represent various parts of the browser window and the current HTML document. You also learned that the history, document, and location objects are all children of the window object.

In this chapter, you’ll take a closer look at the window object itself. As you’ve probably guessed by now, this means you’ll be dealing with browser windows. A variation of the window object also enables you to work with frames, as you’ll see later in this chapter.

The window object always refers to the current window (the one containing the script). The self keyword is also a synonym for the current window. As you’ll learn in the next sections, you can have more than one window on the screen at the same time and can refer to them with different names.

# ## Properties of the window Object

Although there is normally a single window object, there might be more than one if you are using pop-up windows or frames. As you learned in Chapter 15, the document, history, and location objects are properties (or children) of the window object. In addition to these, each window object has the following properties:

# ## WHAT YOU'LL LEARN IN THIS CHAPTER:

+   - How to access and use the window object hierarchy
+   - How to create new windows with JavaScript
+   - How to delay your script's actions with timeouts
+   - How to display alerts, confirmations, and prompts
+   - How to build a frameset
+   - How to link between frames and windows
+   - How to use JavaScript to work with frames
+   - How to use inline frames