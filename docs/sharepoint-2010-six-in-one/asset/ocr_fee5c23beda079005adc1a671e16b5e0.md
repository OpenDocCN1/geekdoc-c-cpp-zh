# SharePoint as a Presentation Layer

Anyone who works with data knows that a key principle is to have a single source of data rather than attempting to maintain multiple sources of the same information. SharePoint 2010 has a number of tools, services, and methods that allow data owners to maintain their existing data sources outside SharePoint, enable users to create new shareable data sources inside SharePoint, and facilitate data synchronization when multiple copies of data must be created.

Jumping between systems and web pages can make for a confusing user experience, which may ultimately affect efficiency. This challenge sometimes leads organizations to use SharePoint as a one-stop shop for data from disparate locations, regardless of where data is being surfaced from, but all within a consistently styled environment. Administrators and organizational stakeholders also want the platform to take on the organizational brand, rather than the out-of-the-box SharePoint look.

SharePoint branding is covered in detail in Chapters 4–6.

# External Data

Where organizations have existing data, SharePoint has a number of integration points for accessing data outside the platform. This can be particularly useful in the workplace when users need information from an application that they are not familiar with or which only a limited number of people may be licensed to use. The Business Data Catalog (BDC) can create connections to external data, for both reading and writing as necessary. External Lists can be used to display data directly from tables outside SharePoint as if they were lists in SharePoint. Finally, SharePoint Designer and Visual Studio can be used to create controls and other SharePoint components that surface data from other sources.

The BDC can create connections that may be used as fields in lists or libraries. This enables users to create views of data that include SharePoint-sourced data alongside externally sourced data in the same display table or chart.

For example, an organization may have a document library for product support documentation in which documents are grouped by product name. Rather than create a list of products in SharePoint when a list likely already exists somewhere else, SharePoint can connect directly to the existing list. When a new document is added to the library, the user assigns a product name to the document. As new products are added and removed or names are changed, the field in SharePoint is automatically updated and the source list can be maintained in the current location without needing to update additional lists. This goes a long way toward maintaining data consistency and integrity throughout the organization. It’s also easier for users when they don’t see different information in different places.

BDC connections can be used in a number of ways, which are covered in greater detail starting in Chapter 10.

External Lists are another way for users to interact with existing data (stored outside of SharePoint) within the SharePoint context. SharePoint can configure a connection to a database table and view or edit the data as if it were stored in a SharePoint list — using the existing new item, edit item, and view item pages they are familiar with. This allows users who are comfortable with