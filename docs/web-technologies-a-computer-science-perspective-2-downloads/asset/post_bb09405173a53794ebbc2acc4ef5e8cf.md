
**TABLE 2.6 Basic XML Content Specifications**

| Specification Type | Syntax | Content Allowed |
|---|---|---|
| Empty | EMPTY | None |
| Arbitrary | ANY | Any content (no restrictions) |
| Sequence | (elt1, elt2, ...) | Sequence of elements that must appear in order specified |
| Choice | (elt1 | elt2 | ...) | Exactly one of the specified elements must appear |
| Character data | (#PCDATA) | Arbitrary character data, but no elements |
| Mixed | (#PCDATA | elt1 | elt2 | ...)* | Any mixture of character data and the specified elements in any order |

as the content model). Several basic XML content specifications are shown in Table 2.6. These basic specifications are sufficient for defining the content model for many XHTML elements. For instance, the element type declaration for the br element is

```
<!ELEMENT br EMPTY>
```

In addition to the basic specifications shown, more sophisticated specifications may be formed by appending one of the iterator characters of Table 2.7 to the basic sequence and choice content specification types. So, for example, the XHTML DTD element type declaration

```
<!ELEMENT select (optgroup|option)>
```

is a choice specification type modified with the + iteration character, and says that a select element may contain any number of optgroup and option elements in any order, as long as one or the other of these two appears at least once. Furthermore, sequence and choice specifications (optionally with iterator characters) can be nested, and an element name within a sequence or choice may have an iterator character suffixed to it. For example, the XHTML 1.0 Strict element type declaration for table is

```
<!ELEMENT table (caption?, (col*|colgroup*), thead?, tfoot?, (tbody|tr+))>
```

**TABLE 2.7 XML Content Specification Iterator Characters**

| Character | Meaning |
|---|---|
| ? | Sequence/choice is optional (appears zero or one times). |
| * | Sequence/choice may be repeated an arbitrary number of times, including none. |
| + | Sequence/choice may appear one or more times. |

This says that a table may optionally begin with a caption, followed optionally by either a sequence of col or colgroup elements, followed optionally by a thead and then optionally by a tfoot and finally a sequence of one or more tbody or tr elements. If you are familiar with BNF notation, you should see some clear similarities between the XML syntax for content specifications and BNF notation.

The keyword #PCDATA ("parsed character data") used in defining the character data and mixed content types represents any string of characters excluding less-than and ampersand, which are excluded because they represent the start characters for markup.

## 2.10.2 Attribute List Declarations

An attribute list declaration is included in the DTD for each element that has attributes. As noted earlier, an attribute list declaration begins with the keyword ATTLIST followed by an element type name and specifies the names for all attributes of the named element, the type of data that can be used as the value of each attribute, and default value information. For example, consider the example from the beginning of this section.

```
<!ATTLIST html
lang NMTOKEN #I18N-IED
xmlns:lang NMTOKEN #I18N-IED
dir (ltr|rtl) #IMPLIED
id ID #IMPLIED
xmlns CDATA #FIXED 'http://www.w3.org/1999/xhtml'>
```

Each line after the first is a sequence of three elements: the attribute name, the attribute type, and the default declaration.

The attribute type specifies the type of data that may be specified as the attribute value. Table 2.8 gives the attribute types used in the definition of XHTML 1.0 Strict. The attribute type for the two attributes of the html element is NMTOKEN (name token), which is an XML keyword for a string of characters representing a name ("word"). The ASCII characters that can be used in a NMTOKEN are letters, digits, and the four characters period (.), hyphen (-), underscore (_), and colon (:). A variety of non-ASCII characters that are included in the Unicode Standard can also be used; see [W3C-XML-1.0] for details.

| Attribute Type | Syntax | Usage |
|---|---|---|
| Name token | NMTOKEN | Name (word) |
| Enumerated | (string1 | string2 | ... ) | List of all possible attribute values |
| Identifier | ID | Type for an id attribute |
| Identifier reference | IDREF | Reference to an id attribute value |
| Identifier reference list | IDREFS | List of references to id attribute values |
| Character data | CDATA | Arbitrary character data (except < and &) |

The string (|tr|rt|) is an example of an enumerated attribute type. Specifically, the attribute list declaration just given specifies that the dir attribute can be assigned one of two values: either the string ltr or the string rtl. As shown, the allowable values for an enumerated type are separated by OR (|) symbols. Note that boolean attributes—such as checked attribute of the input element—are also enumerated types, but they have only a single allowable value. So, for example, the checked attribute is declared as follows:

```
checked (checked) #IMPLIED
```

The ID attribute type is illustrated by the id attribute of the html attribute list declaration. An id attribute, as the name implies, supplies an identifying name for its element. Every XHTML 1.0 element has an id attribute, and we have already seen some uses for it on the a and frame elements. We will see many more uses in later chapters. Syntactically, ID values are almost identical to NMTOKEN values, except that an id value is required to begin with a letter, underscore, or colon. Furthermore, XML imposes the constraint that no two attributes in a document are allowed to be assigned the same ID value, while no similar constraint applies to NMTOKENS. In XHTML 1.0, this means that every id attribute must be assigned a value that is distinct from the value of every other id attribute in the document. So the following markup fragment cannot appear in a valid XHTML 1.0 document:

```
<html id="anId" xmlns="http://www.w3.org/1999/xhtml">
...head id="anId">
...
```

An attribute type of IDREF (an id reference) indicates that the value of the associated attribute must be identical to the value of the id of some element of the document. Attributes of this type are used to link one element with another element. For example, a label element can be linked with a form control (such as a text field) in two ways: by including the form control as a child of the label element, as illustrated in Section 2.9, or by explicitly linking to the form control using the for attribute of a label element, which is declared in the XHTML 1.0 Strict DTD as follows:

```
<!ATTLIST label
...	for	IDREF	#IMPLIED
...
>
```

The explicit form of label-to-control linkage is demonstrated by the following markup:

```
<table>
<tr>
<td><label for="username">Your Name</label></td>
<td><input id="username" type="text" name="username" /></td>
</tr>
</table>
```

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

In some cases, the default value of an attribute is not allowed to be overridden by the document. This is indicated by preceding the default value by the XML keyword #FIXED, as illustrated by the xmlns attribute of the html element in the earlier attribute list declaration. So, for example, the following tag is not allowed in a valid XHTML 1.0 document:

```
<html xmlns="http://www.w3.org">
```
