
5. Next to the Tags property, click Add a tag, and then type stockholders; annual meeting. Notice that you typed a semicolon to separate the two tags.
6. Next to the Comments property, click Add comments, and then type Final draft of the financial report to be presented at the April meeting in Phoenix.
7. Next to the Status property, click Add text, and then type Final draft.
8. Next to the Categories property, click Add a category, and then type Financial statements.
9. Next to the Subject property, click Specify the subject, and then type Cooking Craft financial report.
10. Next to the Company property, click Specify the company, and then type Cooking Craft.
11. In the Related People section, next to the Author property, click Add an author, and then type your name to add yourself as an author of the document. See Figure 12-13.

## Figure 12-13 Info screen showing the document properties

![](img/bfb362756a85d7209eea121a5a434438_787_0.png)

If none of the listed properties fit your needs, you can create a custom property. You can either select custom properties from a list of property names or provide your own name. The value associated with the property can be text, a date, a number, or Yes or No. Marta wants to identify the department that created this workbook. Because no department tag appears in the document properties list, you'll add a custom property.

## To add the Department custom property:

1. On the Info screen, at the top of the right pane, click **Properties**, and then click **Advanced Properties**. The Financial Report Properties dialog box opens.
2. Click the **Custom** tab. You enter the custom properties for the workbook here. The Name box includes some common properties that you might want to add to a workbook.
3. In the Name box, click **Department**. The Department property is selected, and the data type is set as Text. You do not need to change this.
4. In the Value box, type **Finance** as the property value.
5. Click the **Add** button. The Department property is added to the Properties box. See Figure 12-14.

## Figure 12-14 Financial Report Properties dialog box

![](img/bfb362756a85d7209eea121a5a434438_788_0.png)

6. Click the **OK** button to close the dialog box and return to the Info screen.

Although the Department property is not listed on the Info screen, it is still part of the document properties. After you save and close a workbook, its properties are available to other programs, including the Windows operating system, to be used in file searches.

## Inspecting a Workbook

The next step in finalizing a workbook is to review its contents for sensitive or personal information that you don't want distributed to others. Personal information can appear in comments and annotations, document properties and metadata attached to the workbook, headers and footers, or hidden worksheets and cells. To determine whether a workbook contains sensitive or personal information, you use the Document Inspector, which searches the workbook to locate data and text that you may want removed. Marta asks you to use the Document Inspector to inspect the workbook and remove any personal information.

## To inspect the Financial Report workbook:

1. On the Info screen, click the Check for Issues button, and then click Inspect Document. A dialog box opens, reminding you to save the workbook.
2. Click the Yes button. The Document Inspector dialog box opens.
3. Make sure all of the check boxes are selected, and then click the Inspect button. Note that the inspector checks the content of the workbook for hidden properties or personal information in all of the selected categories. The inspection results appear in the dialog box. See Figure 12-15.

## Figure 12-15 Document Inspector dialog box

![](img/bfb362756a85d7209eea121a5a434438_789_0.png)

workbook properties that might contain personal information you want to remove

click to remove all personal information from the workbook

4. Scroll through the inspection results.

The Document Inspector located two instances where personal or sensitive information might appear in the workbook. The first relates to issues with document properties and personal information, including the names of the document authors. The second is a hidden worksheet. Marta is fine with releasing the workbook with the list of the document authors, but she uses hidden worksheets to conceal source data and documentation that is useful to her but could be irrelevant or confusing to others. Before Marta finalizes the workbook, you'll remove the hidden sheet.

## To review the hidden worksheet, and then remove it:

1. Click the Close button to close the Document Inspector dialog box.
2. Right-click any sheet tab in the workbook, and then click Unhide on the shortcut menu. The Unhide dialog box opens, displaying a list of all the hidden sheets in the workbook. In this case, the only hidden sheet is the Notes sheet.
3. With the **Notes** sheet name selected, click the **OK** button. The Notes worksheet appears between the Documentation and Financial Summary worksheets. The worksheet contains Marta's to-do list for the project, which is not relevant for colleagues and does not need to be part of the final report. Rather than just deleting the Notes worksheet, you'll hide it again, and then delete it using the Document Inspector.
4. Right-click the **Notes** sheet tab, and then click **Hide** on the shortcut menu. The worksheet is again hidden from view.
5. On the ribbon, click the **File** tab to display the Info screen.
6. On the Info screen, click the **Check for Issues** button, and then click **Inspect Document**.
7. Click the **Yes** button to save the workbook and open the Document Inspector dialog box, and then click the **Inspect** button to rerun the Document Inspector.
8. Scroll down the Document Inspector dialog box to the Hidden Worksheets section, and then click the **Remove All** button. All hidden worksheets are removed from the workbook.
9. Click the **Close** button to close the Document Inspector.

> Use caution when you remove information and data from a workbook with the Document Inspector because you cannot undo the removal.

Note that the Document Inspector will not remove comments, annotations, document properties, and personal information from a shared workbook. If you need to remove this information, be sure to run the Document Inspector *before* sharing the workbook.

> ## Using the Document Inspector to Detect Viruses
>
> In addition to ensuring that no personal or inappropriate information is included in the final version of a workbook, you can use the Document Inspector to verify that the workbook has not been corrupted by a malicious program. Workbook viruses are often signaled by a hidden worksheet or hidden code attached to the file, which you can detect with the Document Inspector. This is a good practice to follow for any workbook you receive from an unknown source.

Another concern when finalizing a workbook is whether anyone working with an earlier version of Excel will have trouble reading the workbook contents. To determine whether a workbook is compatible with those older versions, you can inspect the document for compatibility. The Compatibility Checker flags any content, formatting, or element in the workbook that cannot be transferred to earlier versions of Excel, indicating the severity of the problem. The most serious differences between current and older versions of Excel include:

- **Worksheet size**—Current Excel versions support worksheets that are 16,384 columns by 1,048,576 rows; versions earlier than Excel 2007 have a maximum worksheet size of 256 columns by 65,536 rows.
- **International dates**—Current Excel versions support international date formats such as Hebrew Lunar, Japanese Lunar, and Chinese; versions earlier than Excel 2007 do not.
- **Sparklines**—Current Excel versions support sparklines; versions earlier than Excel 2007 do not.
- **Charts**—Current Excel versions support several charts not supported in earlier Excel versions.
