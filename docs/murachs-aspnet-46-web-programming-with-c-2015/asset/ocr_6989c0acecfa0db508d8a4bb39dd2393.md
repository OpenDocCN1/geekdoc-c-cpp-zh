# How to use the DetailsView control

The following topics present the basics of working with the DetailsView control. However, much of what you'll learn in these topics applies to the FormView control as well.

# An introduction to the DetailsView control

As figure 15-1 shows, the DetailsView control is designed to display the data for a single item of a data source. To use this control effectively, you must provide some way for the user to select which data item to display. The most common way to do that is to use the DetailsView control in combination with another control such as a GridView control or a drop-down list. At the top of this figure, you can see how the DetailsView control works with a drop-down list, and you'll see how it works with a GridView control later in this chapter.

Alternatively, you can enable paging for the DetailsView control. Then, a row of paging controls appears at the bottom of the DetailsView control, and the user can select a data item using those controls. You'll learn how this works in figure 15-3.

As the code example in this figure shows, you use the DataSourceID attribute to specify the data source that a DetailsView control should be bound to. Then, the Fields element contains a set of child elements that define the individual fields to be displayed by the DetailsView control. This is similar to the way the Columns element for a GridView control works.

Notice here that the width of the header section is specified only for the first bound field. Then, this same width is used for the other bound fields. In addition, the width of the item section isn't specified. Because of that, it takes up the remainder of the width of the control. In figure 15-3, you'll see that this works differently when you use Bootstrap classes.

A DetailsView control can be displayed in one of three modes. In ReadOnly mode, the data for the current data source row is displayed but can't be modified. In Edit mode, the user can modify the data for the current row. And in Insert mode, the user can enter data that will be inserted into the data source as a new row.