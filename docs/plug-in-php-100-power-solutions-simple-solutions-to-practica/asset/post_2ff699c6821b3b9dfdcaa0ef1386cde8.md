
## The Companion Website

To save you the effort of typing all the plug-ins in this book, you can download them from this book’s companion website at pluginjavascript.com (see Figure 1-4).

Click the “Download Plug-ins” link to download the file plugin-js.zip, which is an archive file (easily extractable on all operating systems) containing all the plug-ins. Once extracted, in the root of the plug-in-js archive you’ll find the files PJ.js and PJl.js, which contain the plug-ins in a ready-to-use form. Also in the root is a file called ReadMe.txt, which contains the latest details about the plug-ins, including any improvements or updates that have been made since this book was published.

There are also eleven subfolders labeled from 3 to 13, corresponding to chapters in this book. Within each folder you’ll find various example HTML and JavaScript files showing the use of each function that you can load into a browser to try out for yourself. Some plug-ins also make use of Ajax techniques and may include other associated files (such as those with .php extensions), in which case they will be documented in the associated chapter.

![](img/faacab81da20861e0f8059a56e67dfa4_37_0.png)

Figure 1-4 The companion website at pluginjavascript.com

## Including All the Plug-ins

The easiest (and recommended) way for you to use these plug-ins is to load them all into a web page as a complete set, which you can do with the following command, assuming you saved the file PJ.js into the current folder:

```
<script type="text/javascript" src="PJ.js"></script>
```

In fact, by default all modern browsers assume that scripts will be JavaScript, so you can use the following short form, which omits the type= parameter:

```
<script src="PJ.js"></script>
```

Or, if you have PJ.js located elsewhere, such as in the root folder, you change the command slightly to include the path, like this:

```
<script src="/PJ.js"></script>
```

Alternatively, if you use a specific folder for your JavaScript files, such as scripts, you use this command:

```
<script src="scripts/PJ.js"></script>
```

And the compressed version of the file, PJsmall.js, can be included instead, like this:

```
<script src="scripts/PJsmall.js"></script>
```

Immediately following the line that includes the file, you need to add a second line as follows, which will initialize the plug-in, ready for use:

```
<script> Initialize(); </script>
```

The benefits of doing this are that you only need to add a couple of lines to your web pages to have access to all the plug-ins, and there is only one file to change when you modify any plug-ins. Also, at only around 60KB for the raw JavaScript file, it doesn't take very long to load or consume much bandwidth.

What's more, as already mentioned, you can choose to use the compressed version of the file, called PJsmall.js, which is under half the size and can be found in the zip file along with PJ.js. The only difference between the two files is that the larger one has all the functions shown in plain text where they are easy to see and edit if you wish, and the small version is tightly compressed and not easy to understand if you view it. Regardless of this difference, they both work identically to each other.

## Including Single Plug-ins

All of the plug-ins included in this book are tightly integrated with each other, and as you progress through the book you'll see how the later plug-ins rely more and more on earlier ones, until you reach a point where plug-ins that would normally require dozens of lines of code only take up a handful of lines because they can draw on the wealth of features provided by other plug-ins.

Therefore, because you have the option of using the compressed JavaScript file, which takes up less space than even most small images, I don't recommend trying to copy and paste individual plug-ins into your web pages unless reduced size and bandwidth usage are essential, because you will have to follow the subfunctions and sub-subfunctions, until you have located all the dependencies required for a particular plug-in to work.

## Where to Include the JavaScript

The best place to insert the plug-ins is in the head section of your web pages so the whole page will have access to them. The following example (which assumes that `PJsmall.js` is in the document root) illustrates the recommended way to insert the file (shown in bold text):

```
<html>
<head>
<script src="PJsmall.js"></script>
<script>PJ_Initialize()</script>
<title>My Website</title>
</head>
<body>
... Website Contents ...
```

Placing the code in the head section means the file of plug-ins will load in first and, therefore, your own JavaScript code can be placed anywhere you like within the rest of the web page (including in the head) and when it calls one of the plug-in functions it's guaranteed to be available.

## Cherry Picking Code Sections

Although the primary objective of this book is to provide you with a comprehensive toolkit of plug-in JavaScript functions to save you having to reinvent the wheel, I also hope that the full documentation of the plug-ins will make them easy for you to adapt to your own purposes. In fact, I encourage you to take what you can from this book and extend and improve it.

If that means you want to cherry pick a routine from here and a code snippet from there and build your own new plug-ins, then this book will have succeeded in its secondary goal of helping you to take your JavaScript programming skills to the next level.

## Bug Fixing and Reporting

The raw JavaScript plug-ins comprise over 2500 lines of code, which has been tested over and again in as many different conditions as possible. But you should realize that this book represents a major amount of programming and it is inevitable that some unforeseen bugs will show up.

Hopefully there aren't too many of them, and those that there are will be of minimal consequence. Even so, this means that to ensure you have the latest versions, you should grab the plug-ins from the companion website at pluginjavascript.com. Speaking of which, if you come up with any fixes or improvements please send them to me via the website and I'll use them to update the source files and improve their capabilities for all readers—you will be credited in the source code. Please include a note to say that I have your permission to post your code online and in future editions of this book or, sadly, I will not be able to use it.

## Waiting Until the Web Page Has Loaded

Quite often, and particularly on longer web pages, you will not want your JavaScript to run until all elements in a page have loaded. One reason is that the graphics you'll be using may not be ready, or the contents of objects such as divs and spans may not yet be available for manipulation.

Also, some browsers will return incorrect values when a page hasn't yet loaded. For example, if you request the width of the browser too early you may be given a value that doesn't include the vertical scroll bar, and therefore if you try to place anything in that part of the screen (thinking that it is available to you) it will be hidden by a scroll bar.

Some browsers don't even return a semi-useful value. For instance, when asked for the location of an object prior to a page loading, Internet Explorer will always return the coordinates 0,0.

Therefore, you will usually need to place all your JavaScript within the body of the following function:

```
<script>
window.onload = function()
{
    // Your code and all its functions goes here...
}
</script>
```

This makes it so that your code will not get executed until the very last item has been loaded into the web page and has been fully rendered. If you get into the habit of enclosing all your code within this function, you'll ensure that all objects accessed by it are available and avoid error messages and initially unsteady web pages.

By the way, although you could make the call to `Initialize()` here rather than in the `<head>` of a web page, I don't recommend it. `Initialize()` doesn't rely on any elements of the web page since it interacts only with the browser to create global variables and attach functions to some keyboard and mouse events, so you don't need to move it here. Also, placing the call to `Initialize()` right next to the command that loads in the plug-in is sensible practice, as you can't have one without the other.

**TIP** On very busy pages, a long initial delay can be quite annoying because various elements you will be using are simply loaded in and displayed where they lie within the HTML—only later reaching their final destinations and dimensions. The first solution to this is to ensure that you use a CSS (Cascading Style Sheet) (more on that in Chapter 2) that is loaded in right at the start. This will help your page layout to form itself correctly on the fly. Another trick you can use is to assign zero values to the width and height of objects that you don't want the user to see until later, using standard HTML `width=` and `height=` keywords (accepted by tables, images, and other objects). Then, once your code is called after the page has fully loaded, you can give these objects their correct dimensions. Or you can use an element's `style` argument to make it invisible, like this: `style="display:none"`, and then change the property to `visible` when you are ready to display it.
