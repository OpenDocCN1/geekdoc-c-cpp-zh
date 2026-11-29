# Entities and Models

Entities live at the top of the Core Data hierarchy. They describe objects stored inside your database. Entities provide the virtual cookie cutters that specify how each data object is created. When you build new objects, entities detail the attributes and relationships that make up each object. Every entity has a name, which Core Data uses to retrieve entity descriptions as your application runs.

You build entities inside model files. Each project that links against the Core Data framework includes one or more model files. These .xcdatamodeld files define entities, their attributes, and their relationships.

# Building a Model File

Create your model in Xcode by laying out a new data model file. Some iOS templates allow you to include Core Data as part of the project. Otherwise, you create these Xcode model files by selecting File > New > File from the Xcode menu and then choosing iOS > Core Data > Data Model. And next, Enter a name for your new file (this example uses Person), check the targets for your project, and click Save. Xcode creates and then adds the new model file to your project (for example, Person.xcdatamodeld). Click the .xcdatamodeld file in the File Navigator to open it in the editor window shown in Figure 12-1.

![](bbox=[0.18, 0.49, 0.87, 0.85])

Figure 12-1 Xcode’s editor enables you to build managed object definitions for your Core Data applications.