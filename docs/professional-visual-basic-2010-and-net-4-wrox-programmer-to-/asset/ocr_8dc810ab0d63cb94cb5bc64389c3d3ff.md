![](bbox=[0.143, 0.086, 0.792, 0.563])

FIGURE 25-7

Clicking OK triggers Visual Studio to generate your project. When the generation is complete, Visual Studio will display your Word document within the main window, and in the lower right-hand corner you should have your Properties window. This window, shown in Figure 25-8, has two new Interop properties at the bottom. These properties are specific to macro-enabled documents and are not available if you didn't start your project with a macro-enabled document. You can set these properties from their default of false to the new value of true.

These properties cause the VSTO project to regenerate and insert a new property within your project's macro file. To test this, you can start your project; once the project builds, Word will start and open your custom document. Once your document is open, press Alt+F11 to open the Macro Editor. Within the source for the

![](bbox=[0.575, 0.605, 0.93, 0.915])

FIGURE 25-8