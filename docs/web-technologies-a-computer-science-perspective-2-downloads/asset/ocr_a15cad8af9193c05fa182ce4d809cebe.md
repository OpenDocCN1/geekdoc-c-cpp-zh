# TABLE 3.1 Possible Values for media Attribute Defined by HTML 4.01 Standard

| Value | Media Type |
| :--- | :--- |
| all | All types (default) |
| aural | Speech synthesizer |
| braille | Tactile device generating braille characters |
| handheld | Handheld device, such as a cell phone or PDA |
| print | Printer |
| projection | Projector, such as one used to display a large monitor image on a screen |
| screen | Computer monitor |
| tty | Fixed-width character output device |
| tv | Television (monitor with low resolution and little or no scrolling) |

semantics of the “Hello World” page did not change in the previous example: it consisted of a single paragraph containing some text. Put another way, the body elements of the HelloWorld.html and CSSHelloWorld.html files will have exactly the same abstract syntax tree. But by changing the style sheet used by the browser to display this tree, we can achieve different presentations of the same information.

There are significant advantages to having such a separation between the information contained in a document and its presentation. First, it allows the information in the document to be presented without change in a variety of ways. We have already seen an example of this feature for user-selectable alternative style sheets. But CSS can do even more than this. For example, the link element defines a media attribute that can be used to define the types of media for which a style sheet is designed, such as for display on a monitor or output to a printer (see Table 3.1 for a complete list of media types defined by the HTML 4.01 standard). So, for example, if we had used the link elements

```
<link rel="stylesheet" type="text/css" href="style1.css"
media="screen, tv, projection" />
<link rel="stylesheet" type="text/css" href="style2.css"
media="handheld", print" />
```

then the style sheet of style1.css would be used for display on monitors, televisions, and projectors, the style sheet of style2.css for output to handheld devices and printers, and the browser’s default style sheet for all other forms of output. (The example file CSSHelloWorldPrint.html demonstrates this feature: try loading it into your browser and then printing it.) You’ll notice that the title attribute does not appear in the link elements in this example. This is because these style sheets cannot be selected by the user, but instead will apply regardless of user actions. Such style sheets are called persistent and can be recognized by their lack of a title attribute specification in the link element referencing the style sheet.

From a developer’s perspective, another useful feature of using style sheets is that it is relatively easy to give all of the elements on a page a consistent appearance. That is, if we want all of the h1 headers on a page to have a certain size, we can accomplish this easily