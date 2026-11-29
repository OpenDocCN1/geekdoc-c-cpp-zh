| Functional Area | Namespace Name Suffix |
|---|---|
| Core | core |
| XML Processing | xml |
| Functions | functions |
| Database | sql |
| Internationalization | fmt |

# 8.4.3 JSTL Core Actions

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