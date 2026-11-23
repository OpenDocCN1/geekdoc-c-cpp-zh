The CompositionContainer just needs a ComposablePartCatalog to find parts. DirectoryCatalog derives from ComposablePartCatalog. Other catalogs are AssemblyCatalog, TypeCatalog, and AggregateCatalog. Here’s a brief description of these catalogs:

+   DirectoryCatalog — Searches within a directory.

+   The AssemblyCatalog — Searches for parts directly within a referenced assembly. Unlike the DirectoryCatalog, whereby assemblies might change in the directory during runtime, the AssemblyCatalog is immutable and parts cannot change.

+   The TypeCatalog — Searches for imports within a list of types. IEnumerable<Type> can be passed to the constructor of this catalog.

+   The AggregateCatalog — A catalog of catalogs. This catalog can be created from multiple ComposablePartCatalog objects, and it searches in all these catalogs. For example, you can an AssemblyCatalog to search for imports within an assembly, two DirectoryCatalog objects to search in two different directories, and an AggregateCatalog that combines the three catalogs for import searches.

When running the sample application (see Figure 30-6), the SimpleCalculator add-in is loaded, and you can do some calculations with operations supported by the add-in. From the AddIns menu, you can start add-ins that implement the interface ICalculatorExtension and see the user interface from these add-ins in the tab control. Information about exports and changes in the directory catalog is shown with the status information at the bottom. You can also remove an ICalculatorExtension add-in from the add-in directory (while the application is not running), copy the add-in to the directory while the application is running, and do a refresh of the add-ins to see the new add-ins during runtime.

![](bbox=[0.56, 0.33, 0.93, 0.56])

FIGURE 30-6

# SUMMARY

In this chapter, you learned about the parts, containers, and catalogs of the Managed Extensibility Framework (MEF). You’ve learned how an application can be built up with complete independency of its parts and dynamically load parts that can come from different catalogs such as an assembly or directory catalog.

The MEF implementation uses attributes or conventions to find and connect add-ins. You’ve seen the new convention-based registration that allows exporting parts without the need of attributes. This allows using parts where you can’t change the source code to add attributes, and also gives the option to create a framework based on MEF that doesn’t require the user of your framework to add attributes for importing the parts.

You’ve also learned how parts can be lazy loaded to instantiate them only when they are needed. Parts can offer metadata that can give enough information for the client to decide if the part should be instantiated or not.

The next chapter covers the basics of the Windows Runtime to create Windows 8 applications.