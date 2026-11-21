# Using the Visual Studio SDK

In Chapter 15, “Extending the IDE,” we introduced the concept of VSIX projects and Visual Studio extensions. We discussed the fact that extensions are built by adding different project item types to a VSIX project. Code Editor extensions are built the same way: we add project items to a VSIX project. This means that code editor extensions also require the Visual Studio software development kit (SDK) to be installed.

# Note

The Visual Studio SDK, generally speaking, is a collection of tools and project templates that help developers customize the IDE. The SDK is particularly germane to the topic of editor extensions because it ships with a set of project templates and code samples that help kick-start your extension development efforts.

The SDK download links for Visual Studio 2015 are located at the Visual Studio Extensibility center on MSDN: https://www.visualstudio.com/integrate/explore/explore-vside-vsi.

To review from Chapter 15: after downloading and installing the SDK, you see a new set of project templates—including the VSIX project type—available (under the Extensibility category) when you launch the New Project dialog box (see Figure 16.2).

![](bbox=[0.122, 0.506, 0.878, 0.808])

FIGURE 16.2 The VSIX Project template added by the Visual Studio SDK.

Once a VSIX project has been created, editor extensions are built by adding specific project items (which also live under the Extensibility category in the Add New Item dialog).

There are four MEF-centered project types: the Editor Classifier, Editor