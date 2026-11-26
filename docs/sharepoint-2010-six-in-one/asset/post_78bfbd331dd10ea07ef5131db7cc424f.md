
## Introducing Business Connectivity Services

## WHAT'S IN THIS CHAPTER?

- Introducing the various components of Business Connectivity Services (BCS) and its part in SharePoint's Composites capabilities
- Understanding the various solution types available when building a BCS solution and what tools are used to build the solutions
- Identifying what components you have available based on your edition of SharePoint 2010

Organizations generally have data stored in several systems with SharePoint being only one of those systems. The Business Connectivity Services component of Microsoft SharePoint 2010 is a tool for bringing data from external systems into SharePoint and Office. The external data can come from a variety of sources and can be leveraged in your SharePoint environment in a number of ways.

This chapter introduces you to the various components that make up Business Connectivity Services, how it works behind the scenes, what kinds of solutions you can build, and what tools you'll need to get started.

## WHAT IS BCS?

The Business Connectivity Services (BCS) component of Microsoft SharePoint 2010 allows you to define external systems, create models that represent the data in those systems, and then surface that data for use in both SharePoint and Office. An overview of BCS is shown in Figure 10-1.

![](img/39df14430831d855c0b5afca90612649_295_0.png)

The external data being presented by BCS can be accessed using one of the built-in connectors. There is a connector for SQL server databases, which are accessed by ADO.NET, one for connecting to web services, and one for connecting to custom-coded .NET assemblies. Regardless of the source, once the data is accessible to BCS it can then be used in SharePoint and Office in a predictable way.

The idea of integrating external data with SharePoint is not new to the release of Microsoft SharePoint 2010. BCS is the evolution of the Business Data Catalog that shipped with Microsoft Office SharePoint Server 2007. BCS includes a number of improvements over its predecessor, including the ability to both read from and write back to external data sources. Another key improvement with BCS is increased tool support for working with BCS in the form of Microsoft SharePoint Designer 2010 and Microsoft Visual Studio 2010.

By leveraging BCS, power users and site designers in SharePoint (sometimes called information workers) can connect to external systems without knowing the system-specific connection details. Using common building blocks, these information workers can create interactive solutions that incorporate external data.

It is important to note that a BCS solution is not necessarily built to solve one specific business problem, as a custom Web Part might be. BCS is a framework that makes external data available to users of a SharePoint site, so they can quickly build solutions using the external data. This concept is known as Composites.

## BCS and Composites

The feature areas of SharePoint 2010 are sometimes broken up into capabilities, one of which is Composites. Composites allow you to quickly build solutions using reusable components.

One way to look at Composites is to think of building blocks. In Composites, building blocks are first developed and then are assembled by users to build solutions. The building blocks can come from a variety of different sources; for instance, an architect in your organization could build a Web Part that connects to your organization's HR database. A third party could also offer building blocks such as a web service that presents information relevant to your business. SharePoint itself is made up of building blocks such as Web Parts and lists.

Once these building blocks are available, users can construct solutions with them. A solution could be a dashboard that shows user-specific information from your organization's HR database side-by-side with data from a third-party web service. The solution could show relevant SharePoint list and library content alongside data from these other sources. The possibilities are nearly as endless as the possible problems a user might need to solve. That flexibility, along with the speed of solution development is the key to the power of Composites.

BCS makes a number of building blocks available for users to consume and it also facilitates connecting those building blocks to external systems. The administration of BCS was built with awareness of the Composites strategy. Users don't necessarily know the connection details for how to get to the organization's HR database — they just know they need the data and need to know how to use the related building blocks. Similarly, BCS administrators don't need to be concerned with how users will lay out their Web Parts on the page or connect them; they simply need to make the data available.

## External Content Types in Depth

Core to any BCS solution, External Content Types (ECT) are a representation of an entity that exists in an external data source. Though an ECT does not define the connection details for an external system, it does have a property that tells the ECT which external system it should be associated with. This allows solution designers to switch what system an ECT is connected to without having to re-create the ECT from scratch, providing a great deal of flexibility during development.

The external system definition and the ECT together make up a BCS model. If you worked with the Business Data Catalog in SharePoint 2007, you may be painfully familiar with how the BCS model works. Behind the scenes a BCS model is a large XML file that contains metadata about your entities. When building BDC solutions in 2007, you likely had to edit the XML file, which was commonly hundreds or even thousands of lines long. Thankfully, the tool support in 2010 makes manual updates to the BCS model largely unnecessary. Tool support is discussed in detail later in this chapter.

An example of an ECT could be a Customer entity. The Customer entity could be connected to an external system which is configured to talk to a CRM database. Next we'll discuss some of the other properties of an ECT, using Customer as an example.

## Fields

Each ECT contains a list of fields from the external data source that should be made available and their data type. The data types available are similar to what you would find in a database or even a SharePoint list. Some possible fields could include:

- Customer Name field of type String
- Order Count field of type Integer
- Last Order Date field of type DateTime

You do not have to include every field from your external data source. The selection of what fields to display and in what order are actually defined in operations, which are discussed later.

## Associations

Just like entities in external data sources, External Content Types frequently have related entities. BCS supports related entities through the use of associations. An ECT contains the definition of any associations, which define how two ECTs are related. In our Customer example, there could be a related Order entity for which we could define an association. The complexity of your associations can be a factor when choosing how to design your BCS solution. Simple one-to-many associations can be handled in SharePoint Designer, whereas more complex many-to-many associations must be created by editing the BCS model file, probably using Visual Studio.

## Operations

External Content Types typically contain multiple operations, which are sometimes also referred to as methods or MethodInstances. Many different types of operations can be created, although the types available differ depending on the tool you are using. SharePoint Designer supports the common operations listed in Table 10-1. At a minimum your ECT should include the Read Item and Read List operations, because they are required to support read-only scenarios.

## TABLE 10-1: SharePoint Designer Operations

| OPERATION NAME | METHOD INSTANCE TYPE | DESCRIPTION |
| :--- | :--- | :--- |
| Read Item | SpecificFinder | Returns information about a single item |
| Read List | Finder | Returns a list of items |
| Create | Creator | Creates a new item |
| Update | Updater | Updates an item |
| Delete | Deleter | Deletes an item |

A number of more advanced operations are available including StreamAccessor, which allows you to retrieve a binary stream from an external data source. In our Customer example, a StreamAccessor method could retrieve a company logo that is stored in the CRM database. These more advanced operations cannot be leveraged if you are creating your BCS solution with SharePoint Designer.

## Permissions

ECTs can be configured so that only specific users or groups can access them. Administrators can define who has access to execute operations defined on the ECT, who can make changes to the ECT, and even who can set the permissions on the ECT. It's important to note that this is not the same as defining how BCS should connect to the external data. The next chapter walks through the details of defining connections and permissions.
