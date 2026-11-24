XamlCruncher lets you type in XAML and see the resultant objects and visual tree. The magic method that XamlCruncher uses is XamlReader.Load, which you had a brief glimpse of in the PathMarkupSyntaxCode project in Chapter 2. The XAML processed by XamlReader.Load cannot reference event handlers or external assemblies.

Here's a view of the program with some XAML in the editor on the left and the resultant objects in a display area on the right:

![](bbox=[0.12, 0.23, 0.8, 0.53])

The editor doesn't include any amenities. It won't even automatically generate a closing tag when you type a start tag; it doesn't use different colors for elements, attributes, and strings; and it doesn't have anything close to IntelliSense. However, the configuration of the page is changeable: you can put the edit window on the top, right, or bottom.

The application bar has Add, Open, Save, and Save As buttons as well as a Refresh button and a button for application options: