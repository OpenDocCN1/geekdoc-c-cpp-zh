5. Add two new label controls to the form. Set these properties:

# label5:

Text	Author
TextAlign	MiddleLeft

# label6:

Name	lblAuthor
BackColor	White
BorderStyle	Fixed3D
DataBindings	Text: booksDataSet1 – DataTable1.Author
Text	[Blank]
TextAlign	MiddleLeft

The modified form looks like this:

![](bbox=[0.2, 0.38, 0.8, 0.68])

with three new objects added associated with the new virtual table: BooksDataSet1 DataTable1BindingSource DataTable1TableAdapter

6. Modify the data bindings on lblTitle and lblISBN so they are bound to the correct fields in the newly added dataTable1BindingSource. This will insure matching sets of Author, Title and ISBN as we move through the rows of the table. Correspondingly, change all references to the titlesBindingSource in code to refer to the new dataTable1BindingSource. I made such 9 such changes.

7. Save your work (saved in Example 11-2 folder in LearnVCS/VCS Code/Class 11 folder). Run the application and now you'll see the author information has been added: