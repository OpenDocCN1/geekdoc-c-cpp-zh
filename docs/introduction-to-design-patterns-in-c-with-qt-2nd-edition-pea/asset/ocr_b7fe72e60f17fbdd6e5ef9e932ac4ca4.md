programming time and effort. The output of a Designer session is an XML file named classname.ui, where classname is normally specified at the beginning of the Designer session.
In QtCreator, Designer has been included as an embedded “design mode” that is invoked whenever a .ui file opens. Designer can also run as an embedded application inside other Integrated Development Environments (IDEs) for which an appropriate Qt Integration package exists (e.g., Eclipse, Microsoft Developer Studio, Xcode).
A classname.ui file can describe a Designer widget with children, layout, and internal connections. The XML file is translated into a C++ header file, as explained in Section 9.7, but this section is about the use of Designer to compose a GUI.
You can drag widgets from the Widget Box into the central widget, the Widget Editor. After you have some widgets, you can select any of them in the Object Inspector and see its properties in the Property Editor, as shown in Figure 9.5.

![](bbox=[0.11, 0.43, 0.88, 0.8])

# FIGURE 9.5 QtCreator in Design Mode

In the Property Editor, you can change any of the properties, and that change will cause a corresponding change in the classname.ui file. If the property edit changes