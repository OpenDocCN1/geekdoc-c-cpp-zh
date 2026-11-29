
Another problem is determining how much and what type of information the administrator actually requires. For example, you may build a monitoring tool that uses existing server data only to find out that the administrator ends up calculating the value that's really needed. In some cases, an analysis tool that does some or all of the calculation work for the administrator is a better choice than the easy-to-build monitoring tool.

There's also a question of how much automation a tool really needs. Too much automation may give the administrator a false sense of security, making it possible that the tool won't actually prevent the catastrophe it's designed to prevent. Automation should relieve an administrator of needless tedium, not the responsibility of making decisions based on all of the available facts.

Defining the expertise level is something that can be difficult. Even expert administrators may have educational or experiential gaps that prevent them from getting full use from a custom tool. If portability is a concern, but the administrator's true level of expertise is in question, you might consider making a Help option part of the tool. The administrator could always download just the amount of help he or she needs to do the required work.

As you can see, it's not only important to determine exactly what kind of tool to create, but to specify the range of its operation as well. In many cases, a custom built tool starts out as a handy gizmo on the programmer's desktop and ends up in the hands of a user who may not have any idea of what it does. Designing a tool properly from the outset reduces the risk of improper use. Always choose the tool type based on who will use it, rather than on the person who designed it.

Tip Password protection is a requirement for administrative tools. Adding password protection doesn't require much code and can take dangerous tools out of the hands of novice users. The kind of security you add depends on the tool's potential for harm. It always pays to err on the side of security rather than discover your tool caused a server failure.

## Providing Internet Access to Your Tool

There isn't any doubt that you'll use any tool you create on the LAN to get work done, but many administrators are no longer limited to just working at the office. That's where things like dial-up connections come into play. You could conceivably use products like PC Anywhere to create a remote session with your workstation and administer the network that way. However, what happens when work is no longer a local call? At that point, it may be time to look at the Internet solution of a virtual private network (VPN).

Tip While this section of the chapter discusses technologies that are available today, you should also consider technologies that vendors are currently developing. For example, the Simple Object Access Protocol (SOAP) provides a simple means of transferring data from a remote location to a server. SOAP has many advantages in an HTTP environment and none of the disadvantages of older technologies such as DCOM. Of course, SOAP is the new technology on the block, so it's an unproven ally in software development.

Creating a tool that can monitor the server's current temperature or determine whether a hard drive is bad isn't as hard as it used to be. Not only has Microsoft added APIs and various counters to help you out, but some hardware vendors now include the sensors needed to perform some types of monitoring activities as well. As a result, you can get more information about your server than ever before from a remote location.

Of course, getting this information through an Internet connection isn't quite the same as getting it from the server to your workstation on the LAN, but there's a common solution to both problems that will reduce your workload. You can monitor your server from any location if you build the right type of components and install them the right way. All you really need is a counter, a DOM component, and an application that's built to access the remote component.

Gaining access to the information you require isn't the only problem. A tool designed for Internet use also has to be small enough to download if necessary. If you plan to use a browser to access the component on the server, a download may very well be necessary. Using ATL-based COM components is probably the method of choice in such cases, since you'll want to create the smallest possible implementation without losing much in the way of component flexibility.

Another potential problem for tools that can work on the Internet is security. You need to worry about three levels of security.

- The first security issue is unauthorized access. You don't want just anyone to be able to access your server to perform maintenance. Some people might perform maintenance of the unhealthy sort if you do allow them to gain access.

- The second security problem comes in the form of data transmission. Someone with a sniffer could learn your company's most sensitive secrets if you don't protect the flow of information from the remote workstation to the server and back. Encryption is one way to take care of the problem, but you'll also want to minimize the information you transfer from one place to another. In other words, you need to design your tool in such a way that it doesn't request any more information than necessary to get the job done.

- The third security problem is the tool itself. Allowing someone to remove an administrative-level tool from the work site is one sure way to invite them to take it apart to see how it works. Theoretically, someone could gain quite a bit of knowledge by looking at how a tool is put together and analyzing the methods it uses to garner information from your company's server.

Fortunately, Microsoft provides answers to the first two problems as part of Internet Information Server (IIS). You can secure your Web site and require the user to log in using the same methodologies used for logging in to the local network. Since their name and password is encrypted (at least if you use the Windows 2000/XP specific security), there's little chance someone else will discover who they are. Once the user is logged in, you can establish a secure connection with them using certificates. This means that the data will be kept secure as well.

The third problem isn't as easy to solve. You either have to trust the employee or you need to find a way to allow access without giving them the control. Using a Web page is one way to get around the problem. A Web page can act as a front end for the administrator, with all work being done on the server, rather than the client. This solution is limited because everything will get downloaded each time the administrator needs to do anything with the server from a remote terminal. The biggest problems with this solution are speed and flexibility.

## Writing an MMC Snap-In

Windows 2000/XP includes Microsoft Management Console (MMC). This utility allows you to add snap-ins to adjust its current feature set and add functionality. In this section, you'll learn how to build a simple MMC snap-in, which uses two new Windows 2000/XP functions to display and change the names of network servers you've installed. The GetComputerNameEx() function allows you to display the computer's NetBIOS and DNS names. Likewise, the SetComputerNameEx() function will allow you to change these names.

**Note** As of this writing, it's uncertain whether Microsoft will include the ATL MMC SnapIn Wizard as part of the Visual C++ .NET package. However, they'll include the required wizard as part of the Platform SDK (http://www.microsoft.com/msdownload/platformsdk/setuplauncher.aspx).

## An Overview of the Interfaces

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
