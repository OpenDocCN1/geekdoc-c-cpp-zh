# The ProductView class

Figure 23-12 presents the two classes that are used by this application. The ProductView class represents the data for one line in the GridView control for the most viewed products. This class consists of just four properties: ProductID, ProductName, CategoryID, and ViewCount.

# The ProductViewList class

The ProductViewList class represents a list of ProductView objects. This class starts by declaring a private field named list that stores this list. Then, it includes two methods that are used to work with the list.

The public Add method uses the ProductID property of the ProductView object that's passed to it to see if that object is already in the list. It does this by attempting to retrieve an object with the same ProductID from the list. If the object it attempts to retrieve is null, the ProductView object isn't in the list yet, so the method adds it to the list. If the object isn't null, the method increments its ViewCount property by 1.

Note, however, that this method starts by executing the Sleep method of the current thread. This method is included just for testing purposes. It delays the Add method by two seconds to make sure that the update progress control is displayed. Otherwise, the page update may go so fast that the progress control is never displayed. You would of course remove this method after testing.

The other public method, the Display method, sorts the items in the list by the ViewCount property in descending order so the most viewed items will appear at the top of the grid when the list is displayed. Then, it sorts the items by the ProductName property so products with the same number of views will be displayed in alphabetical order.