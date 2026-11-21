# How to use the list controls

If you look back to figure 6-1, you can see that ASP.NET provides five different list controls. The topics that follow will show you how to use them.

# How to create drop-down lists and list boxes

Figure 6-10 presents the properties for creating drop-down lists and list boxes as well as the items that they contain. To illustrate, the aspx code in this figure creates a list box with four list items that lets the user select more than one item. Also, the first item in the list is selected when the list is rendered in a browser.

Note here that the Value property for a list item only has to be coded when the value is different from the content for the list item. That's true for the third item in the list because it's content is “Text Message” and its value is “Text”. In contrast, the values for the other three controls are the same as their content so the Value properties aren’t required.

After you add any list control to a form, you can use the Collection Editor to add the items for the control. In fact, the items in the aspx code were generated from the items in the Collection Editor in this figure. The easiest way to start the Collection Editor for a list control is to click on the control’s smart tag and select Edit Items.

When you first display the ListItem Collection Editor, the list is empty. Then, you can click the Add button below the Members list to add an item to the list. When you do, the item appears in the Members list and its properties appear in the Properties list. The first property lets you disable a list item so it doesn’t appear in the list. The other three properties correspond to those in the second table in this figure. When you set the Text property for an item, the Value property defaults to the same value, but you can change that if that isn’t what you want.

You can also set the items in a list control dynamically, either with code or with a data source control. In fact, you’ve already seen a couple examples of this. For example, the Future Value application of chapter 2 uses code to add items to a monthly investment amount drop-down list. And the product drop-down list on the Order page of the Shopping Cart application of chapter 4 is bound to a SqlDataSource control that gets the items for its list from a database.