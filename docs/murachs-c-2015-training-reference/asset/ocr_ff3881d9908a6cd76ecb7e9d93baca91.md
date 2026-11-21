# The class diagram

![](bbox=[0.15, 0.102, 0.723, 0.412])

# Description

+   - The Customer Maintenance project contains the classes that define the business objects used by the Customer Maintenance application and the database classes that are used to work with the MMABooks database.
+   - The business objects are defined by the Customer and State classes. These objects will hold data from the associated tables in the MMABooks database.
+   - The classes that end with DB, including CustomerDB, StateDB, and MMABooksDB, are the database classes. These classes provide static methods for working with the MMABooks database.
+   - The StateDB class provides a public method for getting a list of states from the States table. The CustomerDB class provides public methods for getting the data for a customer and for adding, updating, and deleting a customer. And the MMABooksDB class provides a public method for getting a connection to the MMABooks database.