A useful data component is provided by the Conceptual layer to enable users to develop object-oriented codes and it is called EntityClient. The EntityClient is a Data Provider with the associated components such as Connection (EntityConnection), Command (EntityCommand), and DataReader (EntityDataReader). The EntityClient is similar to other Data Providers we discussed in the previous sections in this chapter, but it includes new components and functionalities.

The core of ADO.NET 3.5 EF is its Entity Data Model (EDM), and the user can access and use this model using the ADO.NET 3.5 Entity Data Model Tools that includes the EDM item template, the EDM wizard, the EDM Designer, entity mapping details, and the entity model browser.

In the following sections, we will discuss the Entity Data Model and how to use these EDM Tools to create, build, and develop the Entity Data Model and implement it in actual data-driven applications.

First let's take a closer look at the ADO.NET 3.5 Entity Data Model.

# ## 3.4.8.1 ADO.NET 3.5 Entity Data Model

The ADO.NET 3.5 Entity Data Model (EDM) is a data model for defining application data as sets of entities and relationships to which common language runtime (CLR) types and storage structures can be mapped. This enables developers to create data access applications by programming against a conceptual application model instead of programming directly against a relational storage schema.

The following tools are designed to help you work with the EDM:

+   * The ADO.NET 3.5 Entity Data Model item template is available for Visual C# project type, and ASP.NET Web Site and Web Application projects, and launches the EDM Wizard.

+   * The EDM Wizard generates an EDM, which is encapsulated in an .edmx file. The wizard can generate the EDM from an existing database. The wizard also adds a connection string to the App.Config or Web.Config file and configures a single-file generator to run on the conceptual model contained in the edmx file. This single-file generator will generate C# or VB code from the conceptual model defined in the .edmx file.

+   * The ADO.NET EDM Designer provides visual tools to view and edit the EDM graphically. You can open an .edmx file in the designer and create entities and map entities to database tables and columns.

+   * EdmGen.exe is a command-line tool that can be used to also generate models, validate existing models, and perform other functions on your EDM metadata files.

We will provide a detailed discussion for each of these tools in the following sections.

# ### 3.4.8.1.1 Entity Data Model Item Template

The ADO.NET 3.5 EDM item template is the starting point to the EDM tools. The ADO.NET 3.5 EDM item template is available for Visual C# & Visual Basic project types. It can be added to Console Application, Windows Application, Class Library, ASP.NET Web Service Application, ASP.NET Web Application, or ASP.NET Web Site projects. You can add multiple ADO.NET 3.5 EDM items to the same project, with each item containing files that were generated from a different database and/or tables within the same database.