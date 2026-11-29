
The ODBC .NET help file appears in the \Program Files\Microsoft.Net\Odbc.Net directory of your hard drive. Right now, you can't access it from the Start menu unless you add the link manually. The help file contains a good overview of ODBC .NET, but you'll want to augment this information with some Microsoft Knowledge Base articles. Here's the list of articles that I found most helpful. (Unfortunately, none of the coding examples rely on Visual C++, so you'll need to convert any examples from Visual Basic or C#)

- HOW TO: BETA: Use the ODBC .NET Managed Provider in Visual Basic .NET and Connection Strings (http://support.microsoft.com/default.aspx?scid=kb;EN-US;q310985).
- HOW TO: BETA: Use the ODBC .NET Managed Provider in Visual C# .NET and Connection Strings (http://support.microsoft.com/default.aspx?scid=kb;EN-US;q310986).
- HOW TO: BETA: Execute SQL Parameterized Stored Procedures Using the ODBC .NET Provider and C# .NET (http://support.microsoft.com/default.aspx?scid=kb;EN-US;q310130).
- HOW TO: BETA: Execute SQL Parameterized Stored Procedures Using the ODBC .NET Provider and Visual Basic .NET (http://support.microsoft.com/default.aspx?scid=kb;EN-US;q309486).

## Installation Requirements for ODBC .NET

You must install a compatible version of Visual Studio .NET before you install ODBC .NET. The ODBC .NET installation program relies on the existence of the .NET Framework and you'll want the installation program to install any special features in the Visual Studio .NET IDE. ODBC .NET will also require Microsoft Data Access Components (MDAC) version 2.6. Microsoft provides the MDAC support as part of the Visual Studio .NET installation, so you won't need to perform a separate update of this product as indicated on the ODBC .NET download page.

### Browser Alert

Microsoft will very likely include ODBC .NET as part of the Microsoft Developer Network (MSDN) CD. You can also download the current version of ODBC .NET from http://msdn.microsoft.com/downloads/sample.asp?url=/MSDN-FILES/027/001/668/msdncompositedoc.xml. Make certain that you read the online documentation for any late-breaking news before you download and install the product. Otherwise, you might find that the current product implementation breaks some part of your development environment.

One of the problems you could run into when working with ODBC .NET is that the installation program fails to update the providers correctly. The ODBC .NET installation program not only installs new providers, it updates the Microsoft ODBC Administrator to use the new providers as well. It's important to view the presence of the new providers by opening the Microsoft ODBC Administrator and viewing the version numbers on the Drivers tab. Here's an example of a Microsoft ODBC Administrator display with updated providers.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_247_0.png)

## Writing a Managed Database Application

Managed database applications use the same basic structure and have the same features that other managed applications support. You still gain the benefits of automatic memory management, and you'll find it relatively easy to find the classes you need within the .NET Framework.

> **Note**
> 
> This example contains a lot of code, some of which won't appear in the text. The \Chapter 09\ManagedDB folder on the source code CD contains the full source for this example. Make sure you check the source code for data declarations and other programming elements.

Creating a .NET application does seem to require more code than unmanaged applications of similar complexity. The tradeoff is that you gain a little more flexibility and the resulting application is more scalable. The following sections show how to create a basic grid view application using managed code. We'll begin with the grid, look at what you need to create a connection between the database and the grid, and then develop a print routine for the application.

## Creating the Grid View

The DataGrid control is one of the most flexible additions to the .NET Framework. You can use this control to display and manipulate any type of tabular data. In addition, Microsoft supplied both standard and Web versions of the DataGrid control with essentially the same characteristics, so it's relatively easy to move your code from the desktop to the Web. Of course, all of this flexibility comes at a cost—you need to perform substantial setup to obtain the maximum benefit from this control.

> **Browser Alert**
> 
> The DataGrid control has become extremely popular for both Web and desktop development. You'll find a wealth of examples online. For example, if you want to see a simple and easy to understand version of the DataGrid control for ASP development, check http://www.4guysfromrolla.com/webtech/122300-1.shtml. You'll find a relatively good tutorial for using the DataGrid control with ASP .NET at http://www.aspnextgen.com/tutorials.aspx?tutorialid=37. The DevASP.NET Web site (http://www.devasp.net/Net/Search/default.asp?c_id=317) has a complete list of articles and tutorials for ASP development. You can also search for DataGrid examples on GotDotNet (http://gotdotnet.com/) and The Code Project (http://thecodeproject.com/ or http://www.codeproject.com/).

## Creating the DataGrid

The example application uses a DataGrid control to display data from the same Access database we used in Chapter 8. (The example in that chapter presented a form view of the information.) Listing 9-1 shows the code you'll need to create and configure the DataGrid control for this example.

```
Listing 9-1
// Configure the data grid
dataGrid1->CaptionVisible = false;
dataGrid1->DataMember = "FoodOrders";
dataGrid1->DataSource = FoodDataSet;
dataGrid1->Dock = DockStyle::None;
dataGrid1->HeaderForeColor = SystemColors::ControlText;
dataGrid1->Name = "dataGrid1";
dataGrid1->Size = System::Drawing::Size(500, 361);
dataGrid1->Location = System::Drawing::Point(0, 40);
dataGrid1->TabIndex = 0;
dataGrid1->Select();
```

As you can see, we don't actually configure any part of the data presentation with this control. The DataGrid control acts as a data viewing mechanism for the most part. The DataSource property determines which data source the DataGrid control uses for display purposes. The example uses a dataset, but you can use other sources, such as a DataTable, DataView, or DataViewManager (among other data structures). You can even use a single dimensional array or a custom control as a source of data.

The other property that you must set to gain access to data is the DataMember property. A dataset can contain more than one table or view. The DataSource property selects every table the dataset has to offer. The DataMember property selects a particular table within the dataset for display purposes. Other input controls might not require the use of both the DataSource and DataMember properties, so you'll need to spend some time working with these properties if you're experiencing problems displaying data on screen.

Notice that the Location property setting places the DataGrid control below the top of the client area. Later in the example we'll add a ToolBar control that appears at the top of the client area. If you wanted to use the entire client area for the DataGrid control, you could use the Dock property to control its size and location.

## Adding a Main Menu to the Application

This example makes use of a menu to enable the user to perform basic commands. In most cases, a database application will require a menu to avoid cluttering the screen with an endless array of buttons. The menu consists of a main menu with File and Record entries and two submenus to hold the File and Record options. Listing 9-2 shows the menu code for the example.

### Listing 9-2

```
// Configure the main menu.
MenuItem *MainMenuItems[] = { mnuFile, mnuRecord };
mainMenu->MenuItems->AddRange(MainMenuItems);
mnuFile->Index = 0;

// Configure the File menu.
MenuItem *FileMenuItems[] = { mnuFile_Print,
    mnuFile_PrintPreview,
    mnuFile_PageSetup,
    menuSeparator,
    mnuFile_Exit };
mnuFile->MenuItems->AddRange(FileMenuItems);
mnuFile->Text = "&File";
mnuFile_Print->Index = 0;
mnuFile_Print->Shortcut = Shortcut::CtrlP;
mnuFile_Print->Text = "&Print";
mnuFile_Print->add_Click(
    new EventHandler(this, mnuFile_Print_Click));
mnuFile_PrintPreview->Index = 1;
mnuFile_PrintPreview->Text = "Print Pre&view";
mnuFile_PrintPreview->add_Click(
    new EventHandler(this, mnuFile_PrintPreview_Click));
mnuFile_PageSetup->Index = 2;
mnuFile_PageSetup->Text = "Page Setup";
mnuFile_PageSetup->add_Click(
    new EventHandler(this, mnuFile_PageSetup_Click));
menuSeparator->Text = "-";
mnuFile_Exit->Index = 4;
mnuFile_Exit->Text = "E&xit";
mnuFile_Exit->add_Click (
    new EventHandler(this, mnuFile_Exit_Click));

// Configure the Record menu.
MenuItem *RecordMenuItems[] = { mnuRecord_First,
    mnuRecord_Previous,
    mnuRecord_Next,
```
