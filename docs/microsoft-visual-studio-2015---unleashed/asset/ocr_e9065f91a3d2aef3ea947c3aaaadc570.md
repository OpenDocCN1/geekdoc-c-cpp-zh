that are hosted online (see Figure 16.7). You can post your own extensions online as well by visiting http://visualstudiogallery.msdn.microsoft.com/.

![](bbox=[0.122, 0.112, 0.882, 0.392])

# FIGURE 16.7 Finding extensions online.

# Note

The Visual Studio gallery and Visual Studio only fully support extensions packaged with VSIX. MSI-based extensions can be viewed here and installed, but Visual Studio can’t enable or disable them through this UI. VSI-based extensions are not supported at all via the Extensions and Updates window.

# Creating Your Own MEF-Based Editor Extension

You have now learned all the ingredients necessary to build your own extension. Let’s walk through a simple example, end to end, and build an extension that displays some basic code metrics in a window in the corner of the editor. Functionally, you need to accomplish the following:

+   Compute the required code stats by parsing the currently loaded code file

+   Expose a set of properties on a WPF user control to hold those metrics (and which also displays those metrics)

+   Display the WPF user control as an editor viewport adornment

Because this involves creating a new adornment pegged to the editor’s viewport, you have the luxury of starting with the code produced for us by the Viewport Adornment template.

Create a new project called CodeMetricAdornment using the VSIX project template. Then add a new Editor Viewport Adornment item to the project and call it CodeMetricViewportAdornment. Finally, you will add a WPF user control titled CodeMetricDisplayControl. (If you are unfamiliar with WPF or XAML development in general, you may want to read through portions of Chapter 21, “Building WPF Applications.”)