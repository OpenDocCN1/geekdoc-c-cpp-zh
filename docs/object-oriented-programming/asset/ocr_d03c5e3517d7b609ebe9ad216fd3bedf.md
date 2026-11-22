```
HEIGHT = pixels
[ALIGN = alignment]
[VSPACE = pixels]
[HSPACE = pixels]
> [<PARAM NAME = name VALUE = value>]
...
[<PARAM NAME name VALUE = value>]
</APPLET>
```

Here are the attributes of the <APPLET> tag:

+   - CODEBASE: Specifies the directory in which the applet code is to be found
+   - CODE: Refers to the name of the applet file, including the extension `.class`
+   - ALT: Specifies the text that should be displayed on Web browser, if the applet is not displayed due to any reason
+   - NAME: Refers to the name of the other applet displayed on the Web browser
+   - WIDTH: Refers to the width of the space reserved for the applet
+   - HEIGHT: Refers to the height of the space reserved for the applet
+   - ALIGN: Specifies the alignment of the applet: LEFT, RIGHT, TOP, BOTTOM, MIDDLE, BASELINE, TEXTTOP, ABSMIDDLE, or ABSBOTTOM
+   - VSPACE: Allocates space vertically, above and below the applet
+   - HSPACE: Allocates space horizontally, to the right and left around the applet
+   - PARAM NAME: Refers to the name of a parameter to be passed to the applet
+   - PARAM VALUE: Refers to the value of a parameter

The following code snippet shows how to use the APPLET tag in a Web page:

```
<HTML>
<BODY>
<CENTER>
<APPLET
CODE=HelloApplet.class
WIDTH=300
HEIGHT=200 >
</APPLET>
</CENTER>
</BODY>
</HTML>
```

In the preceding code snippet, you are not specifying a code base, therefore, you place HelloApplet.class in the same directory as applet.html. The output of HelloApplet.html file in the Windows Internet Explorer is shown in Figure 15: