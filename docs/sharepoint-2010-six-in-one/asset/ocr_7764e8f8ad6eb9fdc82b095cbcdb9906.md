# Walk-Through: Integration with Word

Microsoft Word includes support for external data in the form of Quick Parts. Quick Parts allow you to insert external data fields into a Word document and support inline editing of that metadata value. An example of a document containing Quick Parts is shown in Figure 11-41.

![](bbox=[0.11, 0.23, 0.63, 0.4])

FIGURE 11-41

In the example, “France,” which appears to be simply text, is actually an External Data Picker control connected to the Sales Territory External Content Type. As shown in Figure 11-42, content editors can modify the Sales Territory field within the content and by doing so can also update the related fields throughout the document.

![](bbox=[0.11, 0.57, 0.63, 0.74])

FIGURE 11-42

Adding a Quick Part is extremely easy, as shown in Figure 11-43. After opening a document from a location that contains a Business Data column, choose Quick Parts from the Insert tab of the Ribbon. From the Document Property submenu, select the field you want to display. Note that not only Business Data columns display in the list — Quick Parts are also a good way to bring any metadata into your Word documents.