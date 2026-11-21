
## How to use the ListView and DataPager controls

In this chapter, you'll learn how to use the ListView and DataPager controls. As you'll see, the ListView control works much like the GridView control you learned about in chapter 14. However, it provides features that make it more versatile than the GridView control. For example, you can use the ListView control to insert rows into a data source, and you can use it to display items from the data source in customized formats. You can also use the DataPager control in conjunction with the ListView control to implement paging.

- How to use the ListView control....................522
- An introduction to the ListView control....................522
- How to configure a ListView control....................524
- How to work with the Layout template....................526
- How to work with the Item template....................528
- How to provide for sorting....................530
- How to provide for paging....................532
- How to customize paging....................534
- How to group ListView data....................536
- A list application that uses a ListView control....................538
- The Product List application....................538
- The aspx file....................540
- How to update ListView data....................544
- How to use buttons to perform update operations....................544
- How to work with the EditItem and InsertItem templates....................546
- How to use events raised by the ListView control....................546
- Perspective....................548

## How to use the ListView control

The ListView control is a highly customizable control that was introduced with ASP.NET 3.5. In the topics that follow, you'll learn the basic skills for defining the content and appearance of this control. In addition, you'll learn how to provide sorting, paging, and grouping for this control.

### An introduction to the ListView control

Figure 16-1 presents a ListView control that provides for updating the data in the Categories table of the Halloween database. As you can see, this control presents the data in a row and column format just like the GridView control. In fact, if you compare this control to the GridView control shown in figure 14-1 of chapter 14, you'll see that these controls look quite similar. The main difference is that the ListView control includes an additional row for inserting a new row into the table.

The first table in this figure lists some of the basic attributes of the ListView control. In most cases, these attributes are set the way you want them by default. If you want to change the location of the row that provides for insert operations, though, you can do that by changing the value of the InsertItemPosition attribute.

To define the layout of a ListView control, you use the templates listed in the second table in this figure. At the least, a ListView control typically contains a Layout template and an Item template. You use the Layout template to define the overall layout of the control, and you use the Item template to define the layout that's used for each item in the data source. You'll see how these and many of the other templates can be used as you progress through this chapter.

## A ListView control that provides for updating a table

| | CategoryID | ShortName | LongName |
|---|---|---|---|
| Delete Edit | costumes | Costumes | Costumes |
| Delete Edit | fx | FX | Special Effects |
| Delete Edit | masks | Masks | Masks |
| Delete Edit | props | Props | Props |
| Insert Clear | | | |

## Basic attributes of the ListView control

| Attribute | Description |
|---|---|
| DataSourceID | The ID of the data source to bind to. |
| DataKeyNames | The names of the primary key fields separated by commas. |
| InsertItemPosition | The location within the ListView control where the InsertItem template is rendered. You can specify FirstItem, LastItem, or None. |

## Template elements used by the ListView control

| Element | Description |
|---|---|
| LayoutTemplate | Defines the basic layout of the control. |
| ItemTemplate | The template used for each item in the data source. |
| ItemSeparatorTemplate | The template used to separate items in the data source. |
| AlternatingItemTemplate | The template used for alternating items in the data source. |
| EditItemTemplate | The template used when a row is being edited. |
| InsertItemTemplate | The template used for inserting a row. |
| EmptyDataTemplate | The template used when the data source is empty. |
| SelectedItemTemplate | The template used when a row is selected. |
| GroupTemplate | The template used to define a group layout. |
| GroupSeparatorTemplate | The template used to separate groups of items. |
| EmptyItemTemplate | The template used for empty items in a group. |

## Description

- The ListView control displays data from a data source using templates. It can be used to edit and delete data as well as insert data.
- The template elements define the formatting that's used to display data. These templates are generated automatically when you configure a ListView control. See figure 16-2 for information on configuring this control.
- The Layout template defines the overall layout of the control. This template includes an element that's used as a placeholder for the data. Then, the other templates are substituted for this placeholder as appropriate.

## How to configure a ListView control

The easiest way to configure a ListView control is to use the Configure ListView dialog box shown in figure 16-2. Before you do that, though, you have to add the ListView control to the page and bind it to a data source. Then, you can use the Configure ListView command in the control's smart tag menu to display this dialog box.

When you use the Configure ListView dialog box to configure a ListView control, Visual Studio generates templates based on the options you choose. If you want to generate templates that use a standard row and column format, for example, you can select the Grid layout as shown here. Then, if you want to add formatting to the templates, you can select a style. In this figure, for example, I selected the Blues style.

The other options in this dialog box let you enable editing, inserting, deleting, and paging. Note that if the data source isn't defined with Update, Insert, and Delete commands, the Enable Editing, Enable Inserting, and Enable Deleting options won't be available. Even so, EditItem and InsertItem templates are generated for the ListView control. If your application won't provide for updating and inserting data, then, you may want to delete these templates.

The Item template that's generated for a ListView control depends on the columns in the data source that the control is bound to and whether you enable editing and deleting. If you enable editing and deleting, Edit and Delete buttons are added to this template. You'll learn more about how these buttons and the other buttons used by the ListView control work later in this chapter.

If you select the Enable Paging option, a DataPager control is also added to the ListView control. The exact format of this control depends on the option you choose from the drop-down list. You'll learn more about this later in this chapter too.

As you select options in the Configure ListView dialog box, a preview of the control is displayed in the Preview window. That way, you can be sure that the ListView control is generated the way you want. And that will save you time later if you need to customize the control.

## The Configure ListView dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_546_0.png)

## Description

- After you add a ListView control and bind it to a data source, you can configure it to generate many of the templates shown in figure 16-1. To do that, you use the Configure ListView dialog box.
- To display the Configure ListView dialog box, choose the Configure ListView command from the control's smart tag menu. Then, you can select a layout and style for the control, and you can enable editing, inserting, deleting, and paging.
- The EditItem and InsertItem templates are generated regardless of whether the data source provides for editing and inserting and whether editing and inserting are enabled for the ListView control.
- If you enable editing, an Edit button is added to the Item and AlternatingItem templates that lets the user switch to edit mode. If you enable deleting, a Delete button is added to the Item and AlternatingItem templates.
- If you enable inserting, the InsertItemPosition attribute is set to LastItem. This causes the InsertItem template to be displayed after the existing rows in the data source.
- If you enable paging, a DataPager control is added to the ListView control. See figures 16-6 and 16-7 for information on how to use this control.
