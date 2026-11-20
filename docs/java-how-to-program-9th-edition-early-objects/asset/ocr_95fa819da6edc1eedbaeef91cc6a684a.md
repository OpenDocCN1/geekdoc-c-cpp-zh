```
```html
<html>
<body>
<applet code = "welcomeApplet.class" width = "300" height = "45">
</applet>
</body>
</html>
```
```

Fig. 23.7 | WelcomeApplet.html loads WelcomeApplet (Fig. 23.6) into an applet container.

(< and >). Lines 2–5 specify the **body element** of the document—this represents the elements that will be displayed in the web page. Lines 3–4 specify an **applet** element that tells the applet container to load a specific applet and defines the size of its display area (its width and height in pixels) in the applet container.

The applet and its corresponding HTML document are normally stored in the same directory on disk. Typically, a browser loads an HTML document from a computer (other than your own) connected to the Internet. However, HTML documents also can reside on your computer (as in Section 23.2). When an applet container encounters an applet element in an HTML document, it loads the applet’s .class file (or files) from the same location that contains the HTML document.

The applet element has several **attributes**. The first attribute in line 3, code = "welcomeApplet.class", indicates that the file WelcomeApplet.class contains the compiled applet class. The second and third attributes in line 3 indicate the **width** (300) and the **height** (45) of the applet in pixels. The </applet> tag (line 4) terminates the applet element that began at line 2. The </html> tag (line 6) terminates the HTML document.

> **Common Programming Error 23.1**
> Forgetting the ending </applet> tag prevents the applet from executing in some applet containers. The appletviewer terminates without indicating an error. Some web browsers simply ignore the incomplete applet element.

> **Error-Prevention Tip 23.1**
> If you receive a MissingResourceException error message when loading an applet into the appletviewer or a browser, check the <applet> tag in the HTML document carefully for syntax errors, such as commas (,) between the attributes.

The appletviewer understands only the <applet> and </applet> HTML tags and ignores all other tags in the document. The appletviewer is an ideal place to test an applet and ensure that it executes properly. Once the applet’s execution is verified, you can add its HTML tags to a web page that others can view in their web browsers.

To execute WelcomeApplet in the appletviewer, open a command window, change to the directory containing your applet and HTML document, then type

```
appletviewer WelcomeApplet.html
```

> **Error-Prevention Tip 23.2**
> Test your applets in appletviewer before executing them in a web browser. Browsers often save a copy of an applet in memory until all the browser’s windows are closed. If you change an applet, recompile it, then reload it in your browser, the browser may still execute the original version of the applet.