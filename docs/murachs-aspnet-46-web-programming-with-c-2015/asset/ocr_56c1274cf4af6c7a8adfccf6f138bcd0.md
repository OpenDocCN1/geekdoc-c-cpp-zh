# # How to customize paging

Figure 14-7 shows how you can customize the way paging works with a GridView control. To start, the two properties in the first table let you enable paging and specify the number of data rows that will be displayed on each page. The default setting for the second property is 10.

You can also customize the appearance of the pager area by including a PagerSettings element between the start and end tags of a GridView control. Then, you can use the properties in the second table for the customization. The most important of these properties is Mode, which determines what buttons are displayed in the pager area. If, for example, you set the mode to NextPrevious, only Next and Previous buttons will be displayed.

If you specify Numeric or NumericFirstLast for the Mode property, individual page numbers are displayed in the pager area so the user can go directly to any of the listed pages. You can then use the PageButtonCount property to specify how many of these page numbers should be displayed in the pager area. Note that if you specify NumericFirstLast, the first and last buttons are displayed only if the total number of pages exceeds the value you specify for the PageButtonCount property and the first or last page isn’t displayed.

The remaining properties in this table let you control the text or image that’s displayed for the various buttons. By default, the values for the First, Previous, Next, and Last buttons use less-than and greater-than signs, but the example shows how you can change the text for these buttons.

When you use paging, you should know that, by default, all of the rows from the data source are retrieved each time a different page is displayed. If the data source contains a large number of rows, this can be inefficient. Because of that, ASP.NET 4.5 added two properties to the GridView control that you can use to read just the rows you need for each page.

The first property, AllowCustomPaging, lets you enable custom paging. Then, when the user clicks a pager control to display another page of data, the application can respond to the PageIndexChanging event. Among other things, the event handler for this event must set the second new property, VirtualItemCount, to the total number of rows in the data source. For more information on how to code this event handler, please see online help.