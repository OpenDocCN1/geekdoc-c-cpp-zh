and that object inherits from another object, then the second object will be searched, and so on with any object from which the second object inherits until the property is found or the inheritance list is exhausted.

You can see from this discussion that every variable reference in EL—implicit or otherwise—resolves either to a Java object or to null. Similarly, when the JSP set element is used to assign a value to an EL variable, the value is stored using a call to setAttribute() and therefore must be stored as an Object. JSP automatically handles conversions between simple data types and their corresponding wrapper classes, such as Integer.

Finally, EL also allows function calling, although the language itself defines no functions. Instead, all functions are defined as part of the tag library mechanism described later. Syntactically, an EL function call is simply a function name followed by parentheses which optionally contain a comma-separated list of arguments, such as

```
fn:toLowerCase(param["username"])
```

Note that the function name is considered a qualified name and may be prefixed, as illustrated in this example. The namespace prefix allows JSP to determine which tag library defines the function.

# 8.4.2 JSP Markup

JSP markup can appear anywhere within a document where markup is syntactically allowed by XML. There are three categories of JSP element types: scripting, directive, and action. We will deal with each of these categories in turn.

The scriptlet element of Figure 8.1 is one type of scripting element, that is, an element that can be used to directly insert Java statements or expressions into the servlet translated from a JSP document. As indicated earlier, for the most part we would like to have a clear separation between Java code and the JSP layer of a web application, so I won’t cover scripting elements further here.

The directive.page element of Figure 8.1 is an example of a JSP directive element, that is, an element used to provide direction to the JSP translator itself. There are only two types of directive available for use in a JSP document: page and include. The page directive (directive.page element) has a variety of attributes that may be set. We have already seen that the contentType attribute is used to set the value of the Content-Type header field of the HTTP response. Note that this attribute can also be used to override the default UTF-8 encoding of the result document by using markup such as

```
<jsp:directive.page contentType="text/html;charset=ISO-8859-1" />
```

Some of the other page directive attributes are listed in Table 8.5. Multiple page directive attributes can be included in a single page directive using the standard XML syntax of separating attribute specifications with white space. Alternatively, multiple directive.page elements may be included in a single document, although for all of the attributes shown, any attribute appearing in multiple elements must have the same value in every element. Also, if the contentType attribute appears, then it should appear at the beginning of the