latest browsers, as long as it would “gracefully degrade” to work on older browsers. This mostly meant testing on a few older browsers and hoping it worked, and there was always the possibility of problems in browsers that didn’t support the latest features.

Ironically, you might expect browsers that lack the latest features to be older, less popular ones, but some of the biggest problems are with brand-new browsers—those included with mobile phones and other new devices, all of which are primitive compared to the latest browsers running on computers.

One new approach to web design that addresses this problem is known as progressive enhancement. The idea is to keep the HTML documents as simple as possible so that they’ll definitely work in even the most primitive browsers. After you’ve tested that and made sure the basic functionality is there, you can add features that make the site easier to use or better looking for those with new browsers.

If you add these features unobtrusively, they have little chance of preventing the site from working in its primitive HTML form. Here are some guidelines for progressive enhancement:

+   - Enhance the presentation by adding rules to a separate CSS file. Try to avoid using HTML markup strictly for presentation, such as <em> for boldface or <blockquote> for an indented section.

+   - Enhance behavior by adding scripts to an external JavaScript file.

+   - Add events without using inline event handlers, as described in Chapter 19, “Responding to Events,” and later in this chapter.

+   - Use feature sensing, described later this chapter, to ensure that JavaScript code only executes on browsers that support the features it requires.

# Adding Event Handlers

In Chapter 19, you learned that there is more than one way to set up an event handler. The simplest way is to add them directly to an HTML tag. For example, this <body> tag has an event handler that calls a function called Startup.

```
<body onLoad="Startup();">
```

This method still works, but it does mean putting JavaScript code in the HTML page, which means you haven’t fully separated content and

> **NOTE**
> The term progressive enhancement first appeared in a presentation and article on this topic by Steve Champeon. The original article, along with many more web design articles, is available on his company’s web site at http://hesketh.com/.