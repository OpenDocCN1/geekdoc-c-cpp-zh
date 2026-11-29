![](bbox=[0.273, 0.088, 0.663, 0.428])

+   14. To view the completed animation, click on the View button. Press Esc to exit the viewing area.
+   15. The only thing left to do is save your animated GIF file. Use the File | Save As command to do that. You could use any filename, but for the purposes of this example, save the file as AnimatedTime.GIF.

# Designing the Animation Application

In the previous sections, I mentioned that the .NET Framework provides only two-dimensional drawing capabilities. However, it does provide one easy to use feature that you'll find very appealing: the ability to show animated files on screen. This section shows how you'll use the animated GIF created in the previous section on animating it on a standard desktop application. The part that will amaze you is just how easy it is to present the animation.

To begin this example, create a new Managed C++ Application. The example uses a name of "Animated," but you can use any name desired. You'll need to add the drawing namespaces shown here to enable the application to access the .NET Framework functionality.

```
// Libraries used to support application.
#using <System.DLL>
#using <System.Drawing.DLL>
#using <System.Windows.Forms.DLL>

// Add some namespaces.
using namespace System::Windows::Forms;
using namespace System::Drawing;
```