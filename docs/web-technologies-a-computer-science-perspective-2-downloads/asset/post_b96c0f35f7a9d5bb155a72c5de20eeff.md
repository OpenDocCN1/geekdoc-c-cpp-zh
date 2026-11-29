
## TABLE 8.5 Some JSP Page Directive Attributes

| Attribute | Values |
| :--- | :--- |
| session | true (the default) indicates that session implicit object should be created; false means that no session or sessionScope object is available to this document. |
| buffer | none indicates that data written to out should be passed immediately to the response object's PrintWriter rather than being buffered; a positive integer followed immediately by 'kb' indicates that out represents a JspWriter with a buffer of at least the number of kilobytes specified. Default is 8kb. |
| errorPage | Relative URL of application resource to be requested if an uncaught exception occurs in this JSP document. Default is any error page defined in the deployment descriptor, or container-specific otherwise. |
| isErrorPage | true indicates that this document is intended to be used to process exceptions generated in other JSP documents or servlets and should have an exception JSP implicit object defined representing the exception thrown by the other page; false (the default) indicates that no exception object is available. |

document (since it translates into a call to response.setContentType(), which in turn should be called before any response data is generated). A number of other page directive attributes are available; the complete list can be found in Section 1.10.1 of [SUN-JSP-2.0].

The include directive (element directive.include) imports text from another file into the JSP document at the point at which the directive appears. This happens during the translation of the document into a servlet. For example, a JSP document during the directive

```
<jsp:directive.include file=".../common/disclaimer.jsp" />
```

imports the content of the file disclaimer.jsp located in the directory common, which is a sibling of the directory containing this JSP document. If the imported file is written using XML syntax, then it must be well-formed XML. In particular, this means that start and end tags within the file must appear in pairs, and there must be a single root element. A file that is intended for inclusion in a JSP document (or in another file to be included in a JSP document) is known as a JSP segment. A top-level JSP document plus all of the segments it includes—either directly, or indirectly through include directives in segments—is known as a translation unit, because the translator effectively assembles all of the text from these files into a single JSP document, which is then translated.

Finally, the third category of JSP element is the action element, which is an element that is translated into Java servlet code that performs some action. These elements provide so-called standard actions, that is, actions that are required by the JSP specification to be provided by any JSP-compliant container. The JSP tag library mechanism allows additional action elements to be used within a JSP document, which provide custom actions. The JSP Standard Tag Library (JSTL) is a primary source of custom actions, although other tag libraries can also be used.

Several custom actions from the JSTL core functional area are covered in the next subsection. Some standard actions, particularly those related to JavaBeans instances, are covered later.

| Functional Area | Namespace Name Suffix |
|---|---|
| Core | core |
| XML Processing | xml |
| Functions | functions |
| Database | sql |
| Internationalization | fmt |

## 8.4.3 JSTL Core Actions

The JSTL is divided into several separate functional areas, each with its own namespace. The prefix of every JSTL namespace name is http://java.sun.com/jsp/jstl/. Table 8.6 lists all of the JSTL functional areas along with the suffixes of the respective namespace names. So, for example, the namespace name for the functions area is http://java.sun.com/jsp/jstl/functions.

Most of this section is devoted to covering several of the key JSTL actions belonging to the core functional area. However, the other functional areas also provide many useful capabilities. The XML processing area, for example, allows a range of XML-related functions to be performed by a JSP document, including XSLT processing. The functions area provides a variety of standard string processing functions—such as indexOf() and toLowerCase()—that can be included in EL expressions. The functions area also supplies a length() function that can be used to obtain the number of elements in a Map or other collection. The database area allows a JSP document to directly access a database rather than accessing it indirectly through JavaBeans objects (described later), while the internationalization area allows strings representing data such as currency or dates to be formatted appropriately for a given locale. Complete details on the noncore JSTL functional areas are contained in [SUN-JSTL-1.1].

In the remainder of this subsection we will describe the basic features of the JSTL core functional area actions listed in Table 8.7. Before getting into the details of the JSTL elements implementing these actions, a few naming conventions should be noted. When the

| Action | Purpose |
|---|---|
| set | Assign a value to a scoped variable, creating the variable if necessary |
| remove | Destroy a scoped variable |
| out | Write data to out implicit object, escaping XML special characters |
| url | Create a URL with query string |
| if | Conditional (if-then) processing |
| choose | Conditional (if-then-elseif) processing |
| forEach | Iterate over a collection of items |

attribute var is specified in a JSTL element, it represents the name of a scoped variable that is being assigned a value by the element. A scoped variable is a nonimplicit EL variable, that is, an attribute of one of the page, request, session, or application objects. The object containing the attribute is called the scope of the variable; hence the name “scoped variable.” Syntactically, the value of var must be a valid EL variable name; object references, such as obj.prop, are not allowed. The scope attribute in JSTL elements is by convention used to specify the scope of a scoped variable, and must be one of the four values page, request, session, or application if specified. If not specified, page is the default scope unless otherwise indicated. Also note that a given variable name should only appear in at most one of the scopes.

The var and scope attributes are also special in their values must be string literals. With only a few exceptions noted later, the specification for virtually every other JSTL attribute can include one or more EL expressions, as illustrated by specification of the value attribute in the earlier example markup

```
<c:set var="visits" scope="application" value="${visits+1}" />
```

We’re now ready to discuss the JSTL core actions listed in Table 8.7 in some detail. I’ll go through them in their order of appearance in the table.

First, the set action can be used to assign a value to one of three different types of variables: a scoped variable, an element of a java.util.Map, or a property of a JavaBeans object. The example markup just given illustrates the standard syntax used for assignment to a scoped variable. If the variable does not already exist, it is first created. Otherwise, the specified value is assigned to the specified scoped variable.

The syntax for applying set to a Map is slightly different. Recall that conceptually a Map consists of a collection of key-value pairs. The target attribute of set is used to specify the Map to be modified, property is the key, and value is the value to be assigned to the given key. For instance, recalling that the EL implicit object applicationScope is a Map, this means that the following markup syntactically represents assigning the value obtained by evaluating the EL expression visits+1 to the visits key of applicationScope:

```
<c:set target="${applicationScope}"
       property="visits"
       value="${visits+1}" />
```

However, the JWSDL 1.3 version of Tomcat does not allow assignments to EL implicit variables such as applicationScope, so although this markup would compile properly, it would cause a run-time exception if executed.

As with assignments to scoped variables, if set assigns a value to a key that does not exist in a Map (that allows assignments), then the key will automatically be added with the specified value. Using set with JavaBeans objects will be covered in a later section.

The remove action has only two attributes: var and scope. It removes the specified scoped variable from its scope object. More precisely, it removes the attribute with the name given by var from the JSP implicit object named scope (and from the corresponding EL implicit object). If scope is not specified, the EL scope chain is searched
