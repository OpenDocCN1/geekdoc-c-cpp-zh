![](bbox=[0.106, 0.102, 0.814, 0.497])

Figure 3.20 Example of the ADO.NET 3.5 Entity Data Model Designer.

The ADO.NET 3.5 EDM Designer is integrated with the Visual Studio.NET 2008 components. You can view and edit information using the Properties window and errors are reported in the Error List.

Figure 3.20 shows an example of the ADO.NET 3.5 EDM Designer. Two important functionalities of using the EDM Designer are:

Opening the ADO.NET Entity Data Model Designer The ADO.NET 3.5 EDM Designer is designed to work with an .edmx file. The .edmx file is an encapsulation of three EDM metadata artifact files, the CSDL, the SSDL, and the MSL files. When you run the EDM Wizard, an .edmx file is created and added to your solution. You open the ADO.NET EDM Designer by double-clicking on the .edmx file in the Solution Explorer.

Validating the EDM As you make changes to the EDM, the ADO.NET EDM Designer validates the modifications and reports errors in the Error List. You can also validate the EDM at any time by right-clicking on the design surface and selecting Validate Model.

# 3.4.8.1.4 Entity Model Browser

The Entity Model Browser is a Visual Studio tool window that is integrated with the ADO.NET 3.5 EDM Designer. It provides a tree view of the EDM. The Entity Model Browser groups the information into two nodes.

The first node shows the conceptual model. By expanding the underlying nodes, you can view all entity types and associations in the model.