# Chapter 16. Extending the Code Editor

+   - The Extensibility Problem
+   - MEF Architecture
+   - The Visual Studio Editor and MEF
+   - Creating Your Own MEF-Based Editor Extension

You have seen in the preceding chapter that Visual Studio Extension (VSIX) projects provide an easy way to extend the capabilities of the IDE with custom commands, custom tool windows, and overall broad and deep integration points into the Visual Studio shell. There is another set of options available to us with VSIX projects that target customizations and extensions of the code editor. These project items leverage something called the Managed Extensibility Framework (MEF).

MEF is actually a generic architecture pattern, application programming interface (API), and .NET class library for enabling easy “plug-in” extensions for any .NET application. Visual Studio allows for MEF-based extensions in the code editor and will likely embrace MEF more broadly across the entire IDE as time goes on.

This chapter introduces Microsoft’s MEF and how the framework can be applied to extend the Visual Studio code editor.

# The Extensibility Problem

Before getting into the architecture and code-level details of MEF, it is useful to understand the problem or question that MEF is trying to answer. Put simply, that question is this: how can developers allow their applications to be easily extended by others, or conversely how can developers extend existing applications in a simple way?

A variety of hurdles have to be overcome in this space. For instance, how can an application be open for extensions yet closed so that its core functionality cannot be usurped against the intentions of its designers? What developers are really after is a consistent solution that enables dynamic applications to be created and thus enables other developers to extend those dynamic applications using well-known and understood mechanisms.

# Creating Dynamic Applications

Prior to MEF, the work required to create a so-called open-ended .NET application (that is, an application that allows others to contribute code and alter or add to its functionality) was far from a trivial effort. The main issue here is one of discovery and instantiation. The “host” application (the application that supports extensions) needs to have a standard way of identifying and validating code meant to extend the host. And there needs to be a runtime activation approach: how is the plug-in code executed, and what portions of the host app can be affected by the plug-in?