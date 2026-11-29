![](bbox=[0.27, 0.09, 0.66, 0.52])

Figure 9-1 Recipe 9-1 builds this basic table view.

# Data Source Methods

To display a table, even a basic flat one like the one that Recipe 9-1 builds, every table data source must implement three core instance methods. These methods define how the table is structured and provides content for the table:

+   numberOfSectionsInTableView:—Tables can display their data in sections or as a single list. For flat tables, return 1. This indicates that the entire table should be presented as one single list. For sectioned lists, return a value of 2 or higher.

+   tableView:numberOfRowsInSection:—This method returns the number of rows for a given section. For Recipe 9-1's flat list, this method returns the number of rows for the entire table. For more complex lists, you need to provide a way to report back per section. Core Data provides especially simple sectioned table integration, as you'll read about in Chapter 12, “A Taste of Core Data.” As with all counting in iOS, section ordering starts with 0 as the first section.