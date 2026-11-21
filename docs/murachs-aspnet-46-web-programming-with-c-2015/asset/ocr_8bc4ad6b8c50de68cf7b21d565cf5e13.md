# How to configure a ListView control

The easiest way to configure a ListView control is to use the Configure ListView dialog box shown in figure 16-2. Before you do that, though, you have to add the ListView control to the page and bind it to a data source. Then, you can use the Configure ListView command in the control's smart tag menu to display this dialog box.

When you use the Configure ListView dialog box to configure a ListView control, Visual Studio generates templates based on the options you choose. If you want to generate templates that use a standard row and column format, for example, you can select the Grid layout as shown here. Then, if you want to add formatting to the templates, you can select a style. In this figure, for example, you can see the Blues style.

If you use one of the predefined styles, you should know that it adds style attributes to the elements within the templates. Because this isn't a recommended way to use styles, you may want to move these styles to an external style sheet after they're generated. That can make it easier to work with these styles if you want to make changes.

The other options in this dialog box let you enable editing, inserting, deleting, and paging. Note that if the data source isn't defined with Update, Insert, and Delete commands, the Enable Editing, Enable Inserting, and Enable Deleting options won't be available. Even so, EditItem and InsertItem templates are generated for the ListView control. If your application won't provide for updating and inserting data, then, you may want to delete these templates.

The Item template that's generated for a ListView control depends on the columns in the data source that the control is bound to and whether you enable editing and deleting. If you enable editing and deleting, Edit and Delete buttons are added to this template. You'll learn more about how these buttons and the other buttons used by the ListView control work later in this chapter.

If you select the Enable Paging option, a DataPager control is also added to the ListView control. The exact format of this control depends on the option you choose from the drop-down list. You'll learn more about this later in this chapter too.

As you select options in the Configure ListView dialog box, a preview of the control is displayed in the Preview window. That way, you can be sure that the ListView control is generated the way you want. And that will save you time later if you need to customize the control.