Framework (MAF), which is covered in the downloadable Chapter 50, “Managed Add-In Framework.” MAF uses a pipeline for communication between the add-in and the host application that makes the development process more complex but also offers separation of add-ins via appdomains or even different processes. In that regard, MEF is the simpler of these two technologies. MAF and MEF can be combined to get the advantage of each (but also doubles the work).

MEF is built up with parts and containers, as shown in Figure 28-1. A container finds parts from a catalog. The catalog finds parts within an assembly or a directory. The container connects imports to exports and, thus, makes parts available to the hosting application.

![](bbox=[0.08, 0.24, 0.65, 0.53])

# FIGURE 28-1

Here's the full picture of how parts are loaded. Parts are found within a catalog. The catalog uses exports to find its parts. An export provider accesses the catalog to offer the exports from the catalog. Multiple export providers can be connected in chains or for customizing exports, for example, with a custom export provider to only allow parts for specific users or roles. The container uses export providers to connect imports to exports and is itself an export provider.

MEF consists of three large categories: classes for hosting, primitives, and classes for the attribute-based mechanism. Hosting classes include catalogs and containers. Primitive classes can be used as base classes to extend the MEF architecture to use other techniques to connect exports and imports. And of course, the classes that make up the implementation of the attribute-based mechanism with reflection, such as the Export and Import attributes, and classes that offer extension methods make it easier to work with attribute-based parts are also part of MEF.

> The MEF implementation is based on attributes that mark what parts should be exported and map these to the imports. However, the technology is flexible and allows for other mechanisms to be implemented by using the abstract base class ComposablePart and extension methods with reflection-based mechanisms from the class ReflectionModelServices. This architecture can be extended to derive classes from ComposablePart and provide additional extension methods that retrieve information from add-ins via other mechanisms.