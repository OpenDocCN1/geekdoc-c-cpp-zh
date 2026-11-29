# C# Window Form

![](bbox=[0.18, 0.12, 0.9, 0.28])

Figure 3.15 Global representation of the DataSet and other data objects.

queries in a manner more directly tied to the DataSet rather than having to deal with an XML Schema (XSD).

Summarily, the DataSet object is a very powerful component that can contain multiple data tables with all information related to those tables. By using this object, one can easily browse, access, and manipulate data stored in it. We will explore this component in more detail in the following sections when a real project is built.

As we mentioned before, when you build a data-driven project and set up a connection between your project and a database by using ADONET, the data tables in the DataSet can be populated with data coming from your database by using the data query methods or the Fill method. From this point of view, you can consider the DataSet as a data source, and it contains all mapped data tables from the database you connected to your project. In some books, the terminology data source means the DataSet. Figure 3.15 shows a global relationship between the DataSet object, other data objects, and the Visual C# 2008 application.

A DataSet can be typed or untyped, and the difference between them is that the typed DataSet object has a schema and the untyped DataSet does not. In your data-driven applications, it is highly recommended to use the typed DataSet if that is possible because the typed DataSet has more support in Visual Studio 2008.

A typed DataSet object provides an easy way to access the content of the data table fields through strongly typed programming. The so-called strongly typed programming fields uses information from the underlying data scheme, which means that you can directly access and manipulate those data objects related to data tables. Another point is that a typed DataSet has a reference to an XML schema file, and this file has an extension of the .xsd. A complete description of the structure of all data tables included in the DataSet is provided in this schema file.

# 3.4.6.1 DataSet Constructor

The DataSet class has four public overloaded constructors, and Table 3.14 lists two most often used constructors.

The first constructor is used to create a new instance of the DataSet class with a blank parameter. The second constructor is used to create a new instance of the DataSet with the specific name of the new instance.