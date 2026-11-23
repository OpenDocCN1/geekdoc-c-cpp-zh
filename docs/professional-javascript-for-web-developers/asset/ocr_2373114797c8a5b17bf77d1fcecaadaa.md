+   > MSXML2.DOMDocument.4.0 — Not considered safe for scripting, so attempting to use it may result in a security warning.

+   > MSXML2.DOMDocument 5.0 — Also not considered safe for scripting and may cause a security warning.

+   > MSXML2.DOMDocument 6.0 — The most recent version marked safe for scripting.

Of the six versions, Microsoft recommends using only MSXML2.DOMDocument.6.0, which is the most recent and robust version, or MSXML2.DOMDocument.3.0, which is the version that is available on most Windows computers. The last fallback is MSXML2.DOMDocument, which may be necessary for browsers earlier than Internet Explorer 5.5.

You can determine which version is available by attempting to create each and watching for errors. For example:

![](bbox=[0.1, 0.35, 0.15, 0.41])

```
function createDocument(){
    if (typeof arguments.callee.activeXString == "string"){
        var versions = ["MSXML2.DOMDocument.6.0", "MSXML2.DOMDocument.3.0",
            "MSXML2.DOMDocument"],
        i, len;

        for (i=0,len=versions.length; i < len; i++){
            try {
                new ActiveXObject(versions[i]);
                arguments.callee.activeXString = versions[i];
                break;
            } catch (ex){
                //skip
            }
        }
    }

    return new ActiveXObject(arguments.callee.activeXString);
}
```

IEXmlDomExample01.htm

In this function, a for loop is used to iterate over the possible ActiveX versions. If the version isn't available, the call to create a new ActiveXObject throws an error, in which case the catch statement catches the error and the loop continues. If an error doesn't occur, then the version is stored as the activeXString property of the function, so that this process needn't be repeated each time the function is called, and the created object is returned.

To parse an XML string, you must first create a DOM document and then call the loadXML() method. When the document is first created, it is completely empty and so cannot be interacted with. Passing an XML string into loadXML() parses the XML into the DOM document. Here's an example:

```
var xmldom = createDocument();
xmldom.loadXML("<root><child/></root>");
alert(xmldom.documentElement.tagName); //"root"
```