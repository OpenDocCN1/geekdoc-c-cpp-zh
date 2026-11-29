```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>
HelloWorld.html
</title>
</head>
<body>
<p>
Hello World!
</p>
</body>
</html>
```

FIGURE 2.1 “Hello World!” HTML file.

have been suppressed). You can try this example and others in this chapter by downloading the examples from the Web site for this textbook (see the Preface for the address), navigating your browser to the examples for this chapter, and selecting the file indicated by the title of the browser window (HelloWorld.html in this example).

This document, like every HTML document, contains two types of information:

+   - The markup and information which is contained in tags consisting of angle bracket tag delimiters (< and >) plus the text contained between these delimiters.
+   - The character data of the document, which is everything outside of the markup tags and is generally information that is intended to be displayed by the browser. In this case, the character data consists of the two strings HelloWorld.html and Hello World! as well as some white space.

The first tag appearing in the “Hello World!” document (the tag beginning with <!DOCTYPE) is special markup information called the document type declaration. We’ll have more to say about this declaration later. For now, it is enough to observe that a primary function of this tag is to identify the particular version of HTML used to write the remainder of the file. In this case, the file is written in the XHTML 1.0 Strict version. How this version relates to other versions of HTML is discussed in Section 2.2.2.

Everything in the “Hello World!” document following the document type declaration—the text from <html down—is called the document instance. Each of the tags

![](bbox=[0.3, 0.78, 0.7, 0.88])

FIGURE 2.2 Appearance of “Hello World!” document when opened by a web browser.