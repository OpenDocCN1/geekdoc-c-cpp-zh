
## 'Rolodex' Searching of the Books Database

- We will modify Example 11-2 to allow searching for author names that begin with a selected letter of the alphabet. To implement the search, we'll use a 'rolodex' approach (borrowing code from Example 10-5). A DataView object will contain the resulting records. Open Example 11-2. Add a DataView object and set the Table property to booksDataSet1.DataTable1 (the DataTable1 table of the data set). We leave the default name set to dataView1; you may change it if you like.

- Add a BindingSource (default name bindingSource1) object and set the DataSource property to dataView1 (look under Other Data Sources, then frmBooks List Instances). This will give us navigation capabilities for the data view.

- Since the displayed data will now be taken from the binding source for the data view object (rather than the data set object), we need to change the data bindings on the label controls:

  - lblAuthor:
    DataBindings Text: bindingSource1.Author

  - lblTitle:
    DataBindings Text: bindingSource1.Title

  - lblISBN:
    DataBindings Text: bindingSource1.ISBN

- In the code window, change all instances of dataTable1BindingSource to the new binding source, bindingSource1. I found 9 places where this change needs to be made.

- Modify the code in the frmBooks Load procedure (new and/or modified code is shaded). The new code sets up the rolodex buttons (two rows with 13 buttons each - see Example 10-5: private void frmBooks_Load(object sender, EventArgs e) {

```csharp
private void frmBooks_Load(object sender, EventArgs e) {
    int w, l, IStart, t;
    int buttonHeight = 35;
    Button[] rolodex = new Button[26];
    // determine button width (do not round up)
    w = (int)(this.ClientRectangle.Width / 14);
    // center the resulting buttons
    IStart = (int)(0.5 * (this.ClientSize.Width - 13 * w)); l = IStart;
    t = this.ClientSize.Height - 3 * buttonHeight; // create and position 26 buttons
    for (int i = 0; i < 26; i++)
    {
        // create and position new button
        rolodex[i] = new Button();
        rolodex[i].TabStop = false;
        rolodex[i].Text = ((char)(65 + i)).ToString(); rolodex[i].Width = w;
        rolodex[i].Height = buttonHeight;
        rolodex[i].Left = l;
        rolodex[i].Top = t;
        // give cool colors
        // rolodex[i].BackColor = Color.Blue;
        rolodex[i].ForeColor = Color.Yellow;
        // add button to form
        this.Controls.Add(rolodex[i]);
        // add event handler
        rolodex[i].Click += new System.EventHandler(this.Rolodex_Click); // next left
        l += w;
        if (i == 12)
        {
            // move to next row
            l = IStart;
            t += buttonHeight;
        }
    }
    // TODO: This line of code loads data into the 'booksDataSet1.DataTable1' table. You can move, or remove it, as needed.
    this.dataTable1TableAdapter.Fill(this.booksDataSet1.DataTable1);
    // TODO: This line of code loads data into the 'booksDataSet1.Titles' table. You can move, or remove it, as needed.
    this.titlesTableAdapter.Fill(this.booksDataSet1.Titles);
    btnFirst.PerformClick();
}
```

- Use this code in the Rolodex_Click procedure (all new code). In this procedure, we use a RowFilter criteria that finds the first occurrence of an author name that begins with the selected letter button

```csharp
private void Rolodex_Click(object sender, EventArgs e) {
    Button buttonClicked = (Button)sender;
    if (buttonClicked.Text != "Z")
    {
        dataView1.RowFilter = "Author >= '" + buttonClicked.Text + "' and Author < '" + ((char)((int)Convert.ToChar(buttonClicked.Text) + 1)).ToString() + "'";
    }
    else
    {
        dataView1.RowFilter = "Author >= 'Z'";
    }
    bindingSource1.MoveFirst();
    UpdateTitle();
}
```

Let's look at this code a little closer. The **buttonClicked** is determined, then a **RowFilter** value established based on that button's **Text** property (notice all letters are surrounded by single quotes). As an example, if B is pressed, the **RowFilter** is: `dataView1.RowFilter = "Author >= 'B' and Author < 'C'"`; The resulting data view will only have books with authors whose last name begins with the letter B. Notice the letter Z requires its own filter value since there is no letter after Z.

- Save your application (saved in **Example 11-3** folder in the **LearnVCS\VCS Code\Class 11** folder).

![](img/da3db8c23c9184c7b36b2733f0aad18a_1244_0.png)

Test its operation. It appears as:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1244_1.png)

Note, once the program finds the first occurrence of an author name beginning with a selected letter, you can use the navigation buttons to move among the filtered records in the data view. If I click on 'L', I see:

## Complex Data Binding

In previous examples, we have bound a single field value to a single property in a control. This process is known as simple data binding. We can also bind an entire data source (table in a data set or data view) to a control. This process is known as complex data binding. We will look briefly at two controls that support complex data binding: the list box control and the data grid view control.

We have seen the list box control before: In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1247_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_1247_1.png)

This control provides a list of items a user can choose from. The listed items are part of an Items collection.

With complex data binding, the list box Items collection can be bound to a particular field in a database table. To do this, follow these steps:

- Establish a data set or data view object using the procedures outlined in this chapter.
- Set the list box control DataSource property to the appropriate data object.
- Set the list box control DisplayMember property to the desired field to populate the Items collection.

As an example, say we have a DataSet object (myDataSet) for the Titles table in books.accdb. By setting a list box control's DataSource property to myDataSet and the DisplayMember property to Titles.Title (the Title field), the list box would the title of every book in the database. Here's what you

![](img/da3db8c23c9184c7b36b2733f0aad18a_1247_2.png)

would see:

The data grid view control is even more powerful. It is found on the Data tab in the toolbox: In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1248_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_1248_1.png)

This control can display an entire database table (or even a data set generated in code). The table then can be edited as desired.

The DataGridView control is in a class by itself, when considering its capabilities. It is essentially a separate, highly functional program. We'll just look at how to use it to display data. Refer to the Visual C# reference material and other sources for complete details on using the DataGridView control. To display data in the grid view control, follow these steps:

- Establish a data set or data view object using the procedures outlined in this chapter.
- Set the data grid control DataSource property to the appropriate data object.
- Set the data grid control DataMember property to the desired table to display.

As an example, say we have a DataSet object (myDataSet) for the Titles table in books.accdb. By setting a data grid control's DataSource property to myDataSet and the DataMember property to Titles, the data grid will show the entire Titles table. Here's what you would see:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1248_2.png)

## Web Applications

We all know the Internet has become part of everyday life. A great feature of Visual C# is the idea of web forms. With web forms, we can build applications that run on the Internet – web applications. Web applications differ from the Windows applications we have been building. A user (client) makes a request of a server computer. The server generates a web page (in HTML) and returns it to the client computer so it can be viewed with browser software.

Web applications are built in Visual C# using something called ASP.NET (Active Server Pages .NET). ASP.NET is an improved version of previous technologies used to build web applications. In the past, to build a dynamic web application, you needed to use a mishmash of programming technologies. Web pages were generated with HTML (yes, the same HTML used in Chapter 10 to write help files) and programming was done with ASP (Active Server Pages) and VB Script (a scripting language based on Visual Basic).

With ASP.NET, the process for building web applications is the same process used to build Windows applications. To build a web application, we start with a form, add web controls and write code for web control events. There is a visual project component that shows the controls and a code component with event procedures and general procedures and functions.

Like database applications studied earlier, learning about web applications is a course in itself. In these notes, we introduce the idea of web applications. You can use your new programming skills to delve into more advanced references on ASP.NET and web applications. Here, we cover a few web applications topics:

- Address the approaches used to build web applications using web forms.
- Discuss the web form controls and how they differ from their Windows counterparts.
- Demonstrate the process of building web applications with some examples.

Before beginning, you may be asking yourself: is it so easy to build a Visual C# Windows application and it is easily deployed to a user base, why would I need web applications? That's a good question and the answer is you may never need to build web applications. Let's briefly compare web applications and Windows applications.

The biggest advantage to a web application is related to deployment and maintenance. A web application can be used by thousands (even millions) of users at once. They merely access your application via their web browser and use it to perform the programmed tasks. When you need to modify or change your application, you only need to change the application on your server and your entire user base will immediately be using the upgraded version. E-commerce systems, on-line reservation systems and on-line data retrieval systems are obvious web applications.

Some browsers limit the performance of web applications. Some web pages may appear differently to different users. This can cause user confusion. Web application performance can be slow depending on network connections. Web applications are not amenable to power graphical programs such as games or CAD (computer-aided design).
