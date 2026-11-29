| Default Type | Syntax |
| :--- | :--- |
| No default value provided by DTD, attribute optional | #IMPLIED |
| Default provided by DTD, may not be changed | #FIXED followed by any valid value (quoted) |
| Default provided by DTD, may be overridden by user | Any valid value (quoted) |
| No default value provided by DTD, attribute required | #REQUIRED |

In a valid XHTML document, the value of each for attribute—since it is of type IDREF—must exactly match the value of some id attribute within the document. The IDREFS attribute type is similar, except that it allows for a white-space-separated list of id values rather than the single id value allowed by IDREF.

The last attribute in the html element's attribute list declaration, xmlns, has a data type of CDATA. In general, the XML keyword CDATA represents any string of characters that excludes the two characters less-than (<) and ampersand (&), much like the #PCDATA keyword used in element content specifications. In the context of an attribute value, a string of type CDATA must also not contain the quoting character (either " or ') used to enclose the attribute value, as described earlier in Section 2.3.5. As noted in that section, the quote character can be included in an attribute value by using an entity or character reference, such as &quot; or &#34;.

The default declaration for an attribute specifies what value should be used if no value is specified for the attribute in an element of the document or if a value is assigned but does not conform to the attribute's type (for example, if a number is specified as the value for an id attribute in an XHTML document). The default declaration for an attribute can take one of the forms shown in Table 2.9. A value of #IMPLIED means that the corresponding attribute need not be assigned a value in the start tag for the element and that the DTD does not define a default value for the attribute. Instead, it is left up to the application reading the XML document to determine an appropriate default value. For XHTML, this means that the browser assigns a default value of its choice for any attribute marked with the #IMPLIED default.

The DTD itself can also supply a default value for an attribute. The following attribute declaration illustrates this form of default declaration:

```
<!ATTLIST form
  ...
  method   (get|post)   "get"
  ...
>
```

In some cases, the default value of an attribute is not allowed to be overridden by the document. The is indicated by preceding the default value by the XML keyword #FIXED, as illustrated by the xmlns attribute of the html element in the earlier attribute list declaration. So, for example, the following tag is not allowed in a valid XHTML 1.0 document:

```
<html xmlns="http://www.w3.org">
```