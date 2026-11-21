# The code for the Product Maintenance form

Figure 13-11 shows the code for the enhanced version of the Product Maintenance form. Because most of this code is the same as in chapter 12, I've highlighted the key differences here.

First, the products variable that's used by the class to store Product objects is a ProductList object, not a List<> object. As a result, this version of the application can use the features of the ProductList class, such as the indexer, the Fill and Save methods, the overloaded += and -= operators, and the Changed event.

In the Load event handler for the form, the ChangeHandler delegate is used to wire the HandleChange method (which appears at the end of the listing) to the Changed event of the product object. As you have seen in the ProductList class, this event is raised any time a product is added to, removed from, or changed in the product list. Then, the HandleChange method calls the Save method of the products object to save the new list, and it calls the FillProductListBox method to refresh the list box.

After it wires the Changed event, the Load event handler calls the Fill method of the products object to fill the product list. Then, it calls the FillProductListBox method to fill the list box. Notice that this method uses a for loop to retrieve each product in the product list by its index.

The Click event handler for the Add button calls the GetNewProduct method of the New Product form to get a new product. Then, if the Product object that's returned by this method isn't null, the += operator is used to add the product to the product list.

The Click event handler for the Delete button uses an indexer of the ProductList class to retrieve the selected product from the product list. Then, assuming the user confirms that the product should be deleted, it uses the -= operator to remove the product from the list.