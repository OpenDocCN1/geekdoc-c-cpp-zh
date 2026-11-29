names. Likewise, the SetComputerNameEx() function will allow you to change these names.

**Note** As of this writing, it's uncertain whether Microsoft will include the ATL MMC SnapIn Wizard as part of the Visual C++ .NET package. However, they'll include the required wizard as part of the Platform SDK (http://www.microsoft.com/msdownload/platformsdk/setuplauncher.aspx).

# An Overview of the Interfaces

Writing an MMC snap-in requires knowledge of the many interfaces that you can use. Unless you know which interfaces are available and how to use them, you can't communicate with MMC. The first part of the equation is MMC. It's important to know what you can expect in the way of services for your component. Table 16-1 outlines the interfaces that MMC supports.

| Interface | Description |
|---|---|
| IConsole2 | Allows the component to communicate with the console to perform tasks such as setting the Result View Pane column heading text. You'll get a pointer to this interface through the IComponent::Initialize() and IComponentData::Initialize() methods. |
| IConsoleNameSpace2 | Enumerates subcontainers within the Scope Pane. For example, you might create a main node for all of the employees in your company and subcontainers containing employee name and other information. |
| IConsoleVerb | Requests actions from the console such as cut, paste, copy, delete, properties, rename, refresh, and print. Think of action words when you think about this interface. |
| IContextMenuCallback | Adds menu items to a context menu. There's one default context menu associated with the Scope Pane and the Result View Pane within MMC. The default context menu normally contains a Help entry. You'll need to implement any additional context menu items separately. |
| IContextMenuProvider | Creates custom context menus for your snap-in. Use this if the default context menu requires too many changes to implement a property for an item in either MMC pane. For example, you might write a wrapper for an ActiveX control that requires a different context menu than the main snap-in does. |
| IControlbar | Creates control bars for your snap-in. Control bars work just like any application control bar—the main difference is that you're implementing them within MMC instead of a standard application frame. |
| IDisplayHelp | Adds custom help for your snap-in to the main MMC Help. Not every snap-in requires extensive help, but you should at least provide instructions on how to use the snap-in and |