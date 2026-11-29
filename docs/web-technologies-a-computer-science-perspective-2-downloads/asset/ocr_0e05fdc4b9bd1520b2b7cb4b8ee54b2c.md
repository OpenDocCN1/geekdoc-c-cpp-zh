![](bbox=[0.225, 0.095, 0.775, 0.215])

FIGURE 7.29 Browser rendering of XML document from Figure 7.28 after XSLT transformation has been applied.

If the XSLT document of Figure 7.12 is located at the URL HelloWorld.xsl, then if either Mozilla 1.4 or IE6 loads the XML document of Figure 7.28, the browser will apply the XSLT document to the XML document and then display the resulting XHTML document as if it had been loaded into the browser rather than the XML document. The final result in Mozilla is shown in Figure 7.29; by looking at the browser title bar, you can tell that the browser is not simply displaying the character data from the XML document. If you were to view the source of the document, however, you would see only the original XML document, not the generated XHTML.

Alternatively, a CSS style sheet can be applied to an XML document using the xml-stylesheet processing instruction. For example, if HelloWorld.css is a URL for the style sheet

```
/* HelloWorld.css */
message { display: block;
          margin: 8px;
          font-weight: bolder }
```

and the XML document

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- HelloWorldStyledCSS.xml -->
<?xml-stylesheet type="text/css" href="HelloWorld.css"?>
<message>Hello World!</message>
```

is loaded into Mozilla 1.4, then the browser will style the XML document as shown in Figure 7.30.

![](bbox=[0.325, 0.755, 0.675, 0.875])

FIGURE 7.30 Browser rendering of XML document styled using CSS.