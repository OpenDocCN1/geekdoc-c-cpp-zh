![](bbox=[0.085, 0.085, 0.755, 0.465])

# FIGURE 34-4

Now that the transform has been paused, you can explore almost all the same debug information you can when debugging source code. Notice that the debugger is displaying the XSLT, the input document with the current element highlighted, and the output of the transform. Now you can step through the transform line by line. If your XSLT had any scripting, you could also set breakpoints in the scripts and have the same debugging experience.

# Debugging with the Application

If you want to debug a transform and the application at the same time, then you have to make one small change when you create the XslCompiledTransform object. The constructor has an overload that takes a Boolean as a parameter. This parameter is enableDebug. The default is false, which means that even if you have a breakpoint set in the transform, if you run the application code that calls the transform, it will not break. If you set the parameter to true, the debugging information for the XSLT is generated and the breakpoint will be hit. Therefore, in the previous example, the line of code that created the XslCompiledTransform would change to this:

```
XslCompiledTransform trans = new XslCompiledTransform(true);
```

Now when the application is run in debug mode, even the XSLT will have debug information and you again have the full Visual Studio debugging experience in your stylesheets.

To summarize, the key thing to keep in mind when performing transforms is to remember to use the proper XML data store. Use XPathDocument if you do not need editing capabilities, XmlDataDocument if you are getting your data from ADO.NET, and XmlDocument if you need to be able to edit the data. In each case, you are dealing with the same process.

# XML AND ADO.NET

XML is the glue that binds ADO.NET to the rest of the world. ADO.NET was designed from the ground up to work within the XML environment. XML is used to transfer the data to and from the data store and the application or web page. Because ADO.NET uses XML as the transport in remoting scenarios, data can be