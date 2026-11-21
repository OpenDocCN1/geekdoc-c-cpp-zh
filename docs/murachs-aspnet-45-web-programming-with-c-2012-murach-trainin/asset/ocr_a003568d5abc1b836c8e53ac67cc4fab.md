In parts 3 and 4 of figure 15-10, you can see the aspx code for the data source that the DetailsView control is bound to. This data source includes Delete and Update statements that use optimistic concurrency.

A data statement is also included for the drop-down lists that are used to display the categories in the EditItem and InsertItem templates for the CategoryID field. You can see this data source in part 4 of this figure. If you look back at the definitions of the drop-down lists, you’ll see how they’re bound to this data source.

# The code-behind file

Figure 15-11 shows the code-behind file for the Default page of the Product Maintenance application. Even though this application provides complete maintenance for the Products table, only four methods are required. These methods respond to events raised by the DetailsView control. The first three handle database exceptions and concurrency errors for updates, deletions, and insertions.

Note that the error-handling code for the insert method is simpler than the error-handling code for the update and delete methods. That’s because optimistic concurrency doesn’t apply to insert operations. As a result, there’s no need to check the AffectedRows property to see if a concurrency error has occurred.

The last method, DetailsView1_ItemDeleting, handles a problem that can occur when you apply a format to a control that’s bound to the data source. In this case, the currency format is applied to the unit price field in the Item template. Because this application uses optimistic concurrency, the original values of each field are passed to the Delete statement as parameters to make sure that another user hasn’t changed the product row since it was retrieved. Unfortunately, the DetailsView control sets the value of the unit price parameter to its formatted value, which includes the currency symbol. If you allow this value to be passed on to the Delete statement, an exception will be thrown because the parameter value is in the wrong format.

Before the Delete statement is executed, then, the DetailsView1_ItemDeleting method is called. This method removes the currency symbol from the parameter value so the value will be passed to the Delete statement in the correct format.