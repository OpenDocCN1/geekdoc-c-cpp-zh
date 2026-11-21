
```
// Assign the array back to the command object
cmd.Bindings = bindings;
```

## Note

You can create your own named commands that can be launched from a command bar in the IDE (or from the command window for that matter). The Command object itself is added to the Commands collection by calling Commands.AddNamedCommand. The code that runs when the command is executed has to be implemented by an add-in. We cover this scenario in Chapter 15.

## Debugger Objects

The automation object model provides a Debugger object that enables you to control the Visual Studio debugger. You can obtain a Debugger instance through the DTE.Debugger property.

Click here to view code image

```
Dim debugger As EnvDTE.Debugger
debugger = DTE.Debugger
```

With a valid Debugger object, you can do the following:

- Set breakpoints
- Start and stop the debugger for a given process
- Control the various execution stepping actions supported by the debugger, such as Step Into, Step Over, and Step Out
- Issue the Run to Cursor command to the debugger
- Query the debugger for its current mode (for example, break mode, design mode, or run mode)

The following code starts the debugger if it isn't already started.

Click here to view code image

```
Debugger2 debugger =
(Debugger2)_applicationObject.Debugger;

If (debugger.CurrentMode != dbgDebugMode.dbgRunMode)
{
    debugger.Go();
}
```

## Summary

The Visual Studio automation object model is a deep and wide API that exposes many of the IDE components to managed code running as an add-in in the IDE. This chapter documented how this API is organized and described its capabilities in terms of controlling the Visual Studio debugger, editors, windows, tool windows, solutions, and projects.

We also discussed the eventing model exposed by the API and looked at the API's capabilities with regard to accessing the underlying code structure for a project, issuing commands inside the IDE, and editing text documents programmatically.

Using the methods and properties expressed on the automation objects, you can automate common tasks in the IDE and extend Visual Studio in ways that address your specific development tool needs.

In the next chapter, we directly build on the concepts discussed here and specifically walk you through the process of writing Visual Studio add-ins.

## Chapter 15. Extending the IDE

- Creating Your First Extension
- The Structure of an Extension
- A Sample Extension: Color Selector

As robust as Visual Studio is in terms of features and capabilities, its designers cannot anticipate every possible scenario. Nor can Microsoft move at a fast enough clip to deliver enough versions of Visual Studio to satisfy all the various requirements that individual developers or companies might have. So Visual Studio has been constructed in a way that allows .NET developers to reach out and customize the behavior of the IDE or even add new behaviors. This is done via extensions: compiled and deployable modules that are capable of hooking into the Visual Studio IDE to provide new functionality. You can craft your extensions using Visual Basic, Visual C#, or even Visual C++. Extensions have a variety of potential uses and allow you to surface your own custom forms, tool windows, and designers within the IDE. Here are just a few of the things possible with add-ins:

- Create and display custom tool windows
- Expose a custom user interface to end users
- Implement a property page hosted in the Visual Studio Options dialog box
- Publish new commands onto one or more Visual Studio menus
- Add a debugger visualizer
- Dynamically enable or disable menu and toolbar items in the IDE

### Creating Your First Extension

Before getting started, you will need to take care of one prerequisite: installing the Visual Studio software development kit (SDK). The SDK provides the VSIX project template, along with various project item templates, that we will use to build your extension. To start, create a new project; with the SDK installed, you will see a VSIX Project entry under the Extensibility category of your language of choice. Select the project template, and click OK in the New Project dialog (see Figure 15.1).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_682_0.png)

FIGURE 15.1 Selecting the VSIX project type.

### Note

VSIX is simply the name for the deployable package that contains the components of one or more Visual Studio extensions. Physically, they are created as .vsix files. Each file, in addition to its extension payload, will contain metadata that is recognized by the Visual Studio Extension Manager, allowing the extension to be properly installed.

Once the project has been created, the first thing you will notice is the relative lack of content. In fact, initial VSIX projects contain only a single file: the manifest file. This manifest will open by default inside a property editor (see Figure 15.2).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_683_0.png)

FIGURE 15.2 Editing the project manifest information.

### Setting Package Parameters

Using the manifest editor, we can set various pieces of metadata for our extension, including its description, version level, supported languages, author, and so on. Most of this information will show up in your extension’s About box. Others are used for true packaging and labeling information.

Packages (and their contained extensions) can target, and run within, a wide range of Visual Studio version and SKU levels. You can explicitly call out the target versions using the Install Targets tab in the manifest editor (see Figure 15.2).

For example, we could elect to target only Visual Studio 2015 Pro users, or we could support range of all SKUs from Visual Studio 2010 and later. The decision is ours; the desire to reach a large number of potential users by targeting a range of Visual Studio versions is typically tempered by the need to exploit extension features that are only available in a new version of the IDE.

The real content for any extension is created through the use of project item templates. For this first "Hello, World" type sample, we can leave all our manifest details with default values and get on to the business of writing our extension’s functionality.

### Adding Project Items

Every major piece of potential extension capability is represented by its own project item. As we discussed earlier, creating a command that can be triggered from a custom Visual Studio menu selection is one potential way to surface an extension inside of the IDE. And this would be crafted and added into our VSIX project by using a tool window project item. Figure 15.3 shows the available project items.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_684_0.png)

FIGURE 15.3 VSIX project items.

The available project items prefixed with Custom are the traditional Visual Studio extension items. You will see others in the list prefixed with Editor. These are project items that leverage a slightly different framework (the Managed Extensions Framework, MEF) to allow you to customize the code editor inside of Visual Studio. We cover those types of extensions in the next chapter.

Let's add a custom command item.

### Custom Commands

A custom command is nothing more than a menu or toolbar item that kicks off a specific piece of code. To implement a traditional Hello World application, we can first create a menu command within the IDE and then, in response to someone clicking on that command, we can show a MessageBox with our "Hello World" text.

Select the Custom Command project item from the Add New Item dialog (see Figure 15.3), give it a name, and then click OK to add it to the project.

The first thing you will notice is that this one project item template actually creates multiple files for us: a command class file that implements the specifics of our command, image files to use as menu icons, and various package files that integrate and map our command into the IDE. (We'll talk more about these in a bit.)

To implement our command logic, we simply need to write code within the command C# code file. Specifically, because the command class already has plumbing in place to write the command to an event handler, we will add our code to the event handler.
