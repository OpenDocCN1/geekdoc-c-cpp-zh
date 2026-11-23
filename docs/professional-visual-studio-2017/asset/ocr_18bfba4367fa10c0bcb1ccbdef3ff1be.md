# FIGURE 38-8

In order to make Dependency Validation even more useful, it is possible to specify additional constraints on the classes that are part of a layer. Select a layer in the design surface and then open the Properties window (see Figure 38-9).

![](bbox=[0.25, 0.22, 0.75, 0.55])

# FIGURE 38-9

You will notice three properties associated with the layer that allow you to configure the namespaces which are or are not allowed within the layer. Each property is a semicolon-separated list of namespaces. The purpose of the Allowed Namespace Names and Disallowed Namespace Names is relatively self-evident. If a class is in one of those lists, it either can or can't be used within the code in that layer. The Unreferenceable Namespaces item contains a list of namespaces that not only can't be used within the layer, but can't be referenced by any of the assemblies used in the namespace.

# EXPLORING CODE WITH CODE MAPS

Many advanced features in Visual Studio are designed to help you understand and navigate the structure of an existing code base.