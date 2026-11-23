method must be called prior to `transformToDocument()` or `transformToFragment()`. Here's an example:

![](bbox=[0.1, 0.16, 0.13, 0.21])

```
```
var processor = new XSLTProcessor()
processor.importStylesheet(xsltdom);
processor.setParameter(null, "message", "Hello World!");
var result = processor.transformToDocument(xmldom);
```
```

*XsltProcessorExample03.htm*

There are two other methods related to parameters, `getParameter()` and `removeParameter()`, which are used to get the current value of a parameter and remove the parameter value, respectively. Each method takes the namespace URI (once again, typically `null`) and the local name of the parameter. For example:

```
```
var processor = new XSLTProcessor()
processor.importStylesheet(xsltdom);
processor.setParameter(null, "message", "Hello World!");

alert(processor.getParameter(null, "message*")); //outputs "Hello World!."
processor.removeParameter(null, "message");

var result = processor.transformToDocument(xmldom);
```
```

These methods aren't used often and are provided mostly for convenience.

# ## Resetting the Processor

Each `XSLTProcessor` instance can be reused multiple times for multiple transformations with different XSLT style sheets. The `reset()` method removes all parameters and style sheets from the processor, allowing you to once again call `importStylesheet()` to load a different XSLT style sheet, as in this example:

```
```
var processor = new XSLTProcessor()
processor.importStylesheet(xsltdom);

//do some transformations

processor.reset();
processor.importStylesheet(xsltdom2);

//do more transformations
```
```

Reusing a single `XSLTProcessor` saves memory when using multiple style sheets to perform transformations.

# ## Cross-Browser XSLT

The Internet Explorer XSLT transformation is quite different from the `XSLTProcessor` approach, so recreating all of the functionality available in each is not realistic. The easiest cross-browser