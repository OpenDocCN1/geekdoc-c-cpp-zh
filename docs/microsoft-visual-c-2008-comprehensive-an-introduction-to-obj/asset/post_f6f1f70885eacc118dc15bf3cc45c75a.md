
Tags are the markup indicators used in XML and XAML.
Hypertext Markup Language (HTML) is a markup language designed to display data.
Elements specify an XML document's structure.
Start tags delimit XML document elements; they begin with a left angle bracket (<).
End tags delimit XML document elements; they start with a left angle bracket and a forward slash.

The metaphor of a tree describes the structure of an XML document.
The root element is the main element in an XML document tree.
An attribute provides additional information about an element in an XML document.
A version attribute in an XML document specifies the XML version used by the document.
XSL Transformations (XSLT) is a standard for transforming XML documents into other formats.

Stylesheets specify how to render data stored in an XML document.
The World Wide Web Consortium (W3C) is a coalition that develops specifications, guidelines, software, and tools to standardize information and communication on the Web.
A match attribute in an XML file associates a template with an XML element.
The for-each statement in an XML document selects attributes.
Filter operators define criteria in the select attribute in for-each statements in XML documents.

The XmlSerializer class serializes and deserializes objects to and from XML documents.
XML serialization is the process of converting an object's public properties and fields to XML for storage or transport.
XML deserialization re-creates objects in their original states from XML.

Extensible Application Markup Language (XAML, pronounced zammel) is a markup language created by Microsoft for .NET.
Windows Presentation Foundation (WPF) is a presentation system that allows you to build impressive and eye-catching Windows client applications. WPF is included in the Microsoft .NET Framework, and you can build applications with it using any .NET language, such as C# or Visual Basic.
Code-behind is the set of programming language statements that provide functionality for a design.
Globalization is the process of making programs useful and appropriate for cultures worldwide.
Relative positioning involves placing components in positions that depend on the borders of their containers and the placement of other components.
Absolute positioning involves placing components at specific points.

Negotiation is the process of determining the most appropriate layout based on the needs of components.

Child controls are the controls contained by a parent.

An attached property is implemented by a parent control for use by child controls.

A data binding engine is software that connects data and controls.

An engine is software that is the "working part" of a program, as opposed to the parts that affect appearance.

The Binding class binds controls to data.

The binding target is the control in a binding scenario.

The binding source is the data object in a binding scenario.

A routed event is a WPF construct; it is a type of event that can invoke handlers on multiple listeners in an element tree, rather than just on the object that raised the event.

Two-way binding exists when a change in a source causes a change in the target, and any change in the target causes a change in the source.

One-way binding exists when a change in a source causes a change in the target, or a change in the target causes a change in the source.

One-time binding exists when a source provides values for the target just once to initialize it, but no further changes cause any effects.

## REVIEW QUESTIONS

- 1. A _______ is a sequence of characters and symbols that you can insert into text to indicate how a file should look when it is printed or displayed on a computer screen.
  - a. template
  - b. markup
  - c. format
  - d. display diagram

- 2. Which of the following is a legal XML element?
  - a. <age>25</age>
  - b. <salary>12.50</salary>
  - c. <idNum>3454</IDNum>
  - d. <phone>555-1234</phone>

- 3. The identifiers you assign in HTML and XML _______.
  - a. can start with a letter
  - b. can start with a number
  - c. can start with "xml"
  - d. all of the above

- 4. All XML document attributes _______.
  - a. start with a question mark (?)
  - b. are numeric
  - c. appear in quotes
  - d. all of the above

- 5. You can use XSLT to create ______ that specify how to render data stored in an XML document.
  - a. XAML documents
  - b. browsers
  - c. HTML documents
  - d. stylesheets

- 6. Assume you have an XML document named books and its root element is book. Which of the following selects all books?
  - a. <xsl:for-each "books/book">
  - b. <xsl:for-each select="book/books">
  - c. <xsl:for-each select="books/book">
  - d. <xsl:for-each select=books/book>

- 7. Assume you have an XML document named books and its root element is book. Which of the following selects books with a publication date prior to 2009?
  - a. <xsl:for-each select="book/books [pubDate <= 2009]">
  - b. <xsl:for-each select="books/book[pubDate <= 2009]">
  - c. <xsl:for-each select="books/book[pubDate < 2009]">
  - d. both b and c

- 8. The process of converting an object's public properties and fields to XML for storage or transport is XML ______.
  - a. transportation
  - b. conversion
  - c. deserialization
  - d. serialization

- 9. The descendent of XML used for .NET is ______.
  - a. HTML
  - b. XAML
  - c. XML2
  - d. XML++

- 10. WPF is a ______.
  - a. programming language
  - b. markup language
  - c. presentation system
  - d. GUI

- 11. An advantage of using WPF is that it allows an application's logic developers ______.
  - a. to avoid using classes and properties
  - b. to work fairly independently from designers
  - c. to design a program's logic using GUI tools
  - d. to write code and compile it simultaneously

- 12. The programming language statements that provide functionality for a design are called _______.
  - a. code-behind
  - b. hidden implementation
  - c. structured programming
  - d. polymorphism

- 13. The process of making programs useful and appropriate for cultures worldwide is ________.
  - a. culturalization
  - b. globalization
  - c. inclusion
  - d. universalization

- 14. When you open a new WPF project in Visual Studio 2008, ________.
  - a. you can design a window using drag-and-drop tools from the Toolbox
  - b. some XAML code is already written
  - c. both of the above
  - d. none of the above

- 15. A Grid is ________.
  - a. a panel on which components can be placed
  - b. a section of C# code that is collapsible
  - c. another name for a Window
  - d. all of the above

- 16. Which of the following does not represent a group of built-in WPF controls?
  - a. TextBox and PasswordBox
  - b. ContextMenu, Menu, and ToolBar
  - c. Button and RepeatButton
  - d. Radio, Player, and Speaker

- 17. Placing components on a window so that they adapt to display conditions relies on ________ positioning.
  - a. fixed
  - b. absolute
  - c. relative
  - d. negative

- 18. In WPF, the _______ manages the negotiation between controls to determine the most appropriate layout.
  - a. XAML
  - b. layout manager
  - c. operating system
  - d. user

- 19. Which of the following is not a WPF layout?
  - a. Grid
  - b. Canvas
  - c. DockPanel
  - d. Portrait

- 20. Connecting a control to a data source is called data _______.
  - a. binding
  - b. overloading
  - c. tying
  - d. exclusion

## EXERCISES

- 1. a. Create an XML file that holds information about albums in your music collection. Include at least five albums, and store a title, artist, and release year for each. Save the file as musicList.xml.
  - b. Create an XSLT stylesheet that displays the musicList.xml data in a nicely formatted table. Use at least two colors in your table. Save the stylesheet as musicStyle.xsl.
  - c. Create an interactive C# program in which the user can enter titles, artists, and years for five albums in the user's music collection. Then create an XML document from the data. Save the project as CreateAlbumXML.cs.
  - d. Modify the XML file output of the CreateAlbumXML program so that it refers to a stylesheet named musicStyle2.xsl. Modify the musicStyle.xsl stylesheet to accommodate the XML file produced by the CreateAlbumXML program, but retain the same appearance and colors. Save the new stylesheet as musicStyle2.xsl.
  - e. Create a C# program that reads the XML file output of the CreateAlbumXML program and displays the data. Save the file as ReadAlbumXML.cs.

- 2. a. Create an interactive C# program in which the user can enter names and phone numbers for up to 40 friends, and create an XML document from the data. Save the project as CreateFriendListXML.cs.
  - b. Write a C# program that reads the XML file created in Exercise 2a and displays the list of friends and phone numbers. (Remember that the CreateFriendListXML program might store information for up to 40 friends. Note that when you deserialize an XML file into an array of objects, the stored array becomes only as large as needed to accommodate the file.) Save the program as ReadFriendListXML.cs.
