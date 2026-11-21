# Windows Presentation Foundation (Vista Series)

# (B) What is WPF?

Windows Presentation Foundation (Avalon was the code name for WPF) is the new presentation API in WinFX. WPF is a two and three dimensional graphics engine. It has the following capabilities :

+   - Has all equivalent common user controls like buttons, check boxes sliders etc.
+   - Fixed and flow format documents
+   - Has all the capabilities of HTML and Flash
+   - 2D and 3D vector graphics
+   - Animation
+   - Multimedia
+   - Data binding

# (B) What is XAML?

XAML (pronounced as Zammel) is a declarative XML-based language by which you can define object and properties in XML. XAML document is loaded by a XAML parser. XAML parser instantiates objects and set there properties. XAML describes objects, properties and there relation in between them. Using XAML you can create any kind of objects that means graphical or non-graphical. WPF parses the XAML document and instantiates the objects and creates the relation as defined by XAML. So XAML is a XML document which defines objects and properties and WPF loads this document in actual memory.

# (I) What are dependency properties?

These are dependency properties that belong to one class but can be used in another.

Consider the below code snippet :

```
<Rectangle Height="72" Width="131" Canvas.Left="74" Canvas.Top="77" />
```

Height and Width are regular properties of the Rectangle. But Canvas.Top and Canvas.Left is dependency property as it belongs the canvas class. It's used by the Rectangle to specify its position within Canvas.