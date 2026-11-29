The data used to drive the bibliography can come from a database in Unix Refer or Scribe format, for example:

```
@InProceedings(Sketchpad,
    Key="Sutherland",
    Author="Ivan E. Sutherland",
    Title="SketchPad: A Man-Machine Graphical Communication
    System",
    BookTitle="AFIPS Spring Joint Computer Conference",
    Volume=23,
    Year=1963,
    Pages="329-346")
```

This will be automatically converted to:

> [Sutherland 63] | J. E. Sutherland. "SketchPad: A Man-Machine Graphical Communication System," AFIPS Spring Joint Computer Conference. 1963. pp. 329-346.

Alternatively, the user can create the bibliographic database by typing the entries using the full formatting. Having a database of bibliographic references allows the system to create a bibliography using different formatting, for example:

+   3. Sutherland, I. E. SketchPad: A Man-Machine Graphical Communication System. AFIPS Spring Joint Computer Conference, (1963), 329-346.

# Other parts

In a similar way as chapter and section headers, the formatting for page headings and footings, entries in a table of contents and index, figure captions, itemized lists, and even the indenting and spacing for normal paragraphs, can be specified by demonstration. The user simply gives an example of the desired formatting, and the system tries to guess the appropriate style information.

Since any inferencing system will sometimes guess wrong, it is important that the system supply appropriate feedback so the users are confident that they are in control and know what the system is doing. An important component of the research into the demonstrational formatter is to determine an appropriate form for the feedback.