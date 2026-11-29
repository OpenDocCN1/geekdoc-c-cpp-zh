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