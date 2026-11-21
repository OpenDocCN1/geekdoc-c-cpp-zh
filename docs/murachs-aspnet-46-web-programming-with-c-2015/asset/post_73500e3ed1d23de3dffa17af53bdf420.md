
## How to use the DataList control

A DataList control displays items from a repeating data source such as a data table. In the topics that follow, you'll learn how the DataList control works, you'll learn how to create the templates that define a DataList control, and you'll learn how to format a DataList control.

Before I present the DataList control, though, you should know that you can also create a list using the Repeater control like the one you saw in chapter 11. The Repeater control has one major drawback, however. That is, you can't define it using a visual interface. Instead, you have to enter code directly into the aspx file. Because of that, we won't present the Repeater control in this section of the book.

## How the DataList control works

Figure 13-11 shows a simple data list that consists of two columns of data. To create a list like this, you use the DataSourceID property of the DataList control to bind the control to a data source. Then, you define one or more templates within the control that define the content and format of the list.

In the aspx code shown in this figure, you can see that the source of data for the data list is a SQL data source named SqlDataSource2. You can also see that a single Item template is used to create this list. This template includes two label controls that are bound to the Name and UnitPrice columns of the data source. You'll learn about the expressions you use to accomplish this binding later in this chapter. Also, in chapter 18 you'll learn how to make this kind of binding easier with model binding.

## A simple list displayed by a DataList control

![](img/5cb033197cf93d63092d2de16fc45438_484_0.png)

## The aspx code for the DataList control

```
<asp:DataList ID="DataList1" runat="server" DataSourceID="SqlDataSource2">
    <ItemTemplate>
        <asp:Label ID="lblName" runat="server"
            Text='<%# Eval("Name") %>' />
        <asp:Label ID="lblUnitPrice" runat="server"
            Text='<%# Eval("UnitPrice", "{0:C}") %>' />
    </ItemTemplate>
</asp:DataList>
```

## Basic properties of the DataList control

| Property | Description |
|---|---|
| ID | The ID for the DataList control. |
| Runat | Must specify "server." |
| DataSourceID | The ID of the data source to bind the data list to. |

## Description

- A data list displays a list of items from the data source that it's bound to. To bind a data list to a data source, use the Choose Data Source command in the control's smart tag menu.
- To define the information to be displayed in a data list, you create one or more templates. Visual Studio provides a designer interface you can use to create the templates as shown in the next figure.
- To display the data from a column in the data source in a data list, you add a control to a template and then bind that control. See figure 13-15 for more information.
- You can use a DataList control for edit operations as well as display operations. However, you're more likely to use the GridView, DetailsView, FormView, and ListView controls for edit operations.

## How to define the templates for a data list

Figure 13-12 shows you how to define the templates for a data list. The table in this figure lists the templates you're most likely to use. Although you can also create templates that let the user select and edit items in the list, you're not likely to use a DataList control for these functions. Instead, you'll use the GridView, DetailsView, FormView, or ListView controls that are described in the next three chapters.

The only template that's required for a data list is the Item template, which defines how each item in the data source is displayed. Depending on the requirements of your application, though, you may need to use one or more of the other templates as well. For example, you'll typically use a Header template to create headings that are displayed in the first row of the data list.

To define the templates for a data list, you work in template-editing mode. At the top of this figure, for example, you can see the Item template for a list that includes four columns. This template is displayed by default when you enter template-editing mode. To display a different template, you can use the Display drop-down list in the smart tag menu for the control. You can also display a group of related templates by selecting the group name from this list. For example, you can display both the Header and Footer templates by selecting the Header and Footer Templates item.

If a data list consists of two or more columns, you can place the text and controls in each template within a table. That way, you can set the width of each column in the data list by setting the widths of the columns in the table. In addition, if you add two or more templates to a data list, you can align the columns in the templates by setting the widths of the corresponding table columns to the same values. In this illustration, for example, I set the widths of the corresponding columns in the Item template and the Header template to the same values.

Note that if you're using Bootstrap, you don't have to place the contents of each template in a table to set the column widths. Instead, you can assign a Bootstrap CSS column class to the text or control in each column. You'll see how that works later in this chapter.

Before I go on, you should realize that you use templates to define the content of a data list and not its appearance. For example, you use the AlternatingItem template to display different content for every other row in a data list, not to shade or highlight every other row. To format a data list, you use styles as shown in the next figure.

## The Item template in template-editing mode

![](img/5cb033197cf93d63092d2de16fc45438_486_0.png)

## A Header template

![](img/5cb033197cf93d63092d2de16fc45438_486_1.png)

## Common template elements for a data list

| Element | Description |
| :--- | :--- |
| `HeaderTemplate` | Displayed before the first item in the data source. |
| `FooterTemplate` | Displayed after the last item in the data source. |
| `ItemTemplate` | Displayed for each item in the data source. |
| `AlternatingItemTemplate` | Displayed for alternating items in the data source. |
| `SeparatorTemplate` | Displayed between items. |

## Description

- The templates you define for a data list specify what content to display and what controls to use to display it. At the least, you must create an Item template that defines the items from the data source that you want to display.
- To create a template, choose Edit Templates from the smart tag menu for the control to display the control in _template-editing mode_. Then, select the template or group of templates you want to edit from the smart tag menu.
- To add text to a template, click in the template and begin typing. To add a control to a template, drag the control from the Toolbox onto the template, then use the Properties window or the control's smart tag menu to set its properties. When you're finished, choose End Template Editing from the smart tag menu.
- To line up the text and controls in two or more templates, place them in tables within the templates and set the column widths to the same values. Or, if you're using Bootstrap, assign column classes to the text or control in each column.
- When you set the data source for a DataList control, Visual Studio creates a default Item template. This template includes a text box for each column in the data source preceded by text that identifies the column.

## How to format a data list

To format a data list, you can use one of the techniques presented in figure 13-13. If you're using Bootstrap, the best way to format a data list is to use the Bootstrap CSS classes for working with tables. For example, you can use the table and table-striped classes to create a table whose rows have alternating colors. This works because a data list is rendered to a table.

To refresh your memory on some of the Bootstrap classes that are available for working with tables, you can refer back to figure 10-4 in chapter 10. Then, later in this chapter, you'll see how Bootstrap table classes are used with a data list when you review the aspx code for the Product List application.

You can also use the other techniques presented in this figure to format a data list. You can use these techniques instead of Bootstrap classes or in addition to Bootstrap classes. The easiest way to format a data list is to use the Auto Format dialog box. This dialog box lets you select one of 17 predefined schemes that use different combinations of colors and borders for the items in the data list.

Another way to format a data list is to use the Format page of the Properties dialog box shown in this figure. This dialog box lets you set the colors, fonts, alignment, and other formatting options for the data list and each of its templates. Note that you can use this dialog box to customize an Auto Format scheme or to design your own scheme.

The Auto Format and Properties dialog boxes provide convenient ways to format a data list. However, you can also apply formatting directly from the Properties window. To do that, you use the properties in the Appearance and Style sections of this window, which are available when you display the properties by category. The properties in the Appearance section apply to the data list as a whole, and the properties in the Style section apply to the templates that make up the data list. To set the properties for the Item template, for example, you can expand the ItemStyle group, and to set the properties for the Header template, you can expand the HeaderStyle group.

This figure also presents the five style elements you're most likely to use with a data list. When you format the templates in a data list by applying a scheme, by using the Properties dialog box, or by using the Properties window, the appropriate style elements are generated for you. Of course, you can also format a data list by entering style elements directly into the aspx code. That's not usually necessary, however.
