
## Reading Browser Information

In Chapter 15, “Working with the Document Object Model (DOM),” you learned about the various objects (such as window and document) that represent portions of the browser window and the current web document. JavaScript also includes an object called navigator that you can use to read information about the user’s browser.

The navigator object isn’t part of the DOM, so you can refer to it directly. It includes a number of properties, each of which tells you something about the browser. These include the following:

- navigator.appCodeName is the browser’s internal code name, such as Mozilla.

- navigator.appName is the browser’s name, such as Netscape or Microsoft Internet Explorer.

- navigator.appVersion is the version of the browser being used—for example, 5.0 (Windows).

- navigator.userAgent is the user-agent header, a string that the browser sends to the web server when requesting a web page. It includes the entire version information—for example, Mozilla/5.0 (Windows NT 6.1; WOW64; rv:5.0) Gecko/20100101 Firefox/5.0.

- navigator.language is the language (such as English or Spanish) of the browser. This is stored as a code, such as en_US for U.S. English. This property is supported by Chrome, Firefox, Opera, and Safari.

- navigator.platform is the computer platform of the current browser. This is a short string, such as Linux i686, Win32, or MacPPC. You can use this to enable any platform-specific features—for example, ActiveX components.

NOTE As you might have guessed, the navigator object is named after Netscape Navigator, the browser that originally supported JavaScript. Fortunately, this object is also supported by Internet Explorer and most other recent browsers.

### Displaying Browser Information

As an example of how to read the navigator object’s properties, Listing 21.1 shows a script that displays a list of the properties and their values for the current browser.

```
LISTING 21.1 A Script to Display Information About the Browser
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Browser Information</title>
</head>
<body>
<h1>Browser Information</h1>
<p>The <strong>navigator</strong> object contains the
following information about the browser you are using:</p>
<script type="text/javascript">
document.write("<ul>");
document.write("<li>Name:<strong> " +
navigator.appCodeName+"</strong> " +
document.write("<li>Browser Name:<strong> " +
navigator.appName+"</strong> " +
document.write("<li>Browser App Version:<strong> " +
navigator.appVersion+"</strong> " +
document.write("<li>User Agent:<strong> " +
navigator.userAgent+"</strong> " +
document.write("<li>Language:<strong> " +
navigator.language+"</strong> " +
document.write("<li>Platform:<strong> " +
navigator.platform+"</strong> " +
document.write("</ul>");
</script>
</body>
</html>
```

This script includes a basic HTML document. A script is used within the body of the document to display each of the properties of the navigator object using the document.write() statement.

To try this script, load it into the browser of your choice. If you have more than one browser or browser version handy, try it in each one. Firefox's display of the script is shown in Figure 21.1.

![](img/3870a92c21cd6c467f898ec70773caaf_449_0.png)

FIGURE 21.1 Firefox displays the browser information script.

## Dealing with Dishonest Browsers

If you tried the browser information script in Listing 21.1 using certain versions of Internet Explorer, you probably got a surprise. Figure 21.2 shows how Internet Explorer 6.0 displays the script.

There are several unexpected things about this display. First, the navigator.language property is listed as undefined. This isn't much of a surprise because this property isn't supported by Internet Explorer.

More importantly, you'll notice that the word Mozilla appears in the Code Name and User Agent fields. The full user agent string reads as follows:

```
Mozilla/4.0 (compatible; MSIE 6.0; Windows 98)
```

![](img/3870a92c21cd6c467f898ec70773caaf_450_0.png)

FIGURE 21.2 How Internet Explorer 6 displays the browser information script.

Believe it or not, Microsoft did have a good reason for this. At the height of the browser wars, about the time Netscape 3.0 and IE 3.0 came out, it was becoming common to see “Netscape only” pages. Some webmasters who used features such as frames and JavaScript set their servers to turn away browsers without Mozilla in their user agent string. The problem with this was that most of these features were also supported by Internet Explorer.

Microsoft solved this problem in IE 4.0 by making IE's user agent read Mozilla, with the word compatible in parentheses. This allows IE users to view those pages, but still includes enough details to tell web servers which browser is in use.

You've probably already noticed the other problem with Internet Explorer 6.0's user agent string; the portion reading Mozilla/4.0. Not only is IE claiming to be Netscape, but it's also masquerading as version 4.0. Why?

As it turns out, this was another effort by Microsoft to stay one step ahead of the browser wars, although this one doesn't make quite as much sense. Because poorly written scripts were checking specifically for Mozilla/4 for dynamic HTML pages, Microsoft was concerned that its 5.0 version would fail to run these pages. Because changing it now would only create more confusion, this tradition continued with IE 6.0.

Although these are two interesting episodes in the annals of the browser wars, what does all this mean to you? Well, you'll need to be careful when your scripts are trying to differentiate between IE and Netscape and between different versions. You'll need to check for specific combinations instead of merely checking the navigator.appVersion value. Fortunately, there's a better way to handle this, as you'll learn in the next section.

## Cross-Browser Scripting

If all those details about detecting different browser versions seem confusing, here's some good news—in most cases, you can write cross-browser scripts without referring to the navigator object at all. This is not only easier, it's better because browser-checking code is often confused by new browser versions and has to be updated each time a new browser is released.

## Feature Sensing

Checking browser versions is sometimes called browser sensing. The better way of dealing with multiple browsers is called feature sensing. In feature sensing, rather than checking for a specific browser, you check for a specific feature. For example, suppose your script needs to use the document.getElementById() function. You can begin a script with an if statement that checks for the existence of this function:

```
if (document.getElementById) {
 // do stuff
}
```

If the getElementById function exists, the block of code between the brackets will be executed. Another common way to use feature sensing is at the beginning of a function that will make use of a feature:

```
function changeText() {
  if (document.getElementById) return;
  // the rest of the function executes if the feature is supported
}
```

You don't need to check for *every* feature before you use it—for example, there's not much point in verifying that the window object exists in most cases. You can also assume that the existence of one feature means others are supported: If getElementById() is supported, chances are the rest of the W3C DOM functions are supported.

**NOTE**

Feature sensing is also handy when working with third-party libraries, as discussed in Chapter 22. You can check for the existence of an object or a function belonging to the library to verify that the library file has been loaded before your script uses its features.

Feature sensing is a very reliable method of keeping your JavaScript unobtrusive—if a browser supports the feature, it works, and if the browser doesn't, your script stays out of the way. It's also much easier than trying to keep track of hundreds of different browser versions and what they support.

## Dealing with Browser Quirks

So, if feature sensing is better than browser sensing, why do you still need to know about the navigator object? There's one situation where it still comes in handy, although if you're lucky you won't find yourself in that situation.

**TIP**

Peter-Paul Koch's QuirksMode, http://www.quirksmode.org, is a good place to start when you're looking for specific information about browser bugs.

As you develop a complex script and test it in multiple browsers, you might run across a situation where your perfectly standard code works as it should in one browser and fails to work in another. Assuming you've eliminated the possibility of a problem with your script, you're probably run into a browser bug or a difference in features between browsers at the very least. Here are some tips for this situation:

- * Double-check for a bug in your own code.
- * Search the Web to see whether to the code, and you might sidestep the bug.
- * If the problem is that a feature is missing in one browser, use feature sensing to check for that feature.
- * When all else fails, use the navigator object to detect a particular browser and substitute some code that works in that browser. This should be your last resort.
