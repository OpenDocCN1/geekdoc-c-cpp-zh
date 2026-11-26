side-by-side with data from a third-party web service. The solution could show relevant SharePoint list and library content alongside data from these other sources. The possibilities are nearly as endless as the possible problems a user might need to solve. That flexibility, along with the speed of solution development is the key to the power of Composites.

BCS makes a number of building blocks available for users to consume and it also facilitates connecting those building blocks to external systems. The administration of BCS was built with awareness of the Composites strategy. Users don't necessarily know the connection details for how to get to the organization's HR database — they just know they need the data and need to know how to use the related building blocks. Similarly, BCS administrators don't need to be concerned with how users will lay out their Web Parts on the page or connect them; they simply need to make the data available.

# External Content Types in Depth

Core to any BCS solution, External Content Types (ECT) are a representation of an entity that exists in an external data source. Though an ECT does not define the connection details for an external system, it does have a property that tells the ECT which external system it should be associated with. This allows solution designers to switch what system an ECT is connected to without having to re-create the ECT from scratch, providing a great deal of flexibility during development.

The external system definition and the ECT together make up a BCS model. If you worked with the Business Data Catalog in SharePoint 2007, you may be painfully familiar with how the BCS model works. Behind the scenes a BCS model is a large XML file that contains metadata about your entities. When building BDC solutions in 2007, you likely had to edit the XML file, which was commonly hundreds or even thousands of lines long. Thankfully, the tool support in 2010 makes manual updates to the BCS model largely unnecessary. Tool support is discussed in detail later in this chapter.

An example of an ECT could be a Customer entity. The Customer entity could be connected to an external system which is configured to talk to a CRM database. Next we'll discuss some of the other properties of an ECT, using Customer as an example.

# Fields

Each ECT contains a list of fields from the external data source that should be made available and their data type. The data types available are similar to what you would find in a database or even a SharePoint list. Some possible fields could include:

+   - Customer Name field of type String
+   - Order Count field of type Integer
+   - Last Order Date field of type DateTime

You do not have to include every field from your external data source. The selection of what fields to display and in what order are actually defined in operations, which are discussed later.