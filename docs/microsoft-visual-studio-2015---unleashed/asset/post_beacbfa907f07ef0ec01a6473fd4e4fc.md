
## Considering the End User

You can’t start the design process unless you understand how the application will be used and who its intended audience is. Even applications that surface similar feature sets might need to provide significantly different user experiences. An application designed to store medical information might have the same data points and functions but would likely have a different persona if it was designed for the ordinary consumer as opposed to a physician or registered nurse.

Use cases and actual usability labs are both great tools for understanding user expectations, and they provide great data points for preserving that function versus simplicity of design balance.

## Location and Culture

Location and culture figure into the equation as well. The typical form application used in the United States caters to this culture’s expectations by anticipating left-to-right, top-to-bottom reading habits. In this environment, the most important elements of the UI are typically placed in the most prominent position: top and left in the form. Other cultures require this strategy to change based on right-to-left and even bottom-to-top reading traits.

Most controls in Visual Studio directly support right-to-left languages through a RightToLeft property. By setting this property to an appropriate RightToLeft enum value, you can indicate whether the control’s text should appear left to right or right to left or should be based on the setting carried on the parent control. Even the Form class supports this property.

Beyond the RightToLeft property, certain controls expose a RightToLeftLayout property. Setting this Boolean property affects the overall layout within the control. As an example, setting RightToLeftLayout to True for a Form instance causes the form to mirror its content.

> Tip
> Search for “Best Practices for Developing World-Ready Applications” in the Microsoft Developer Network (MSDN) for more detailed information on how to design an application for an international audience.

In addition, simple things such as the space allocated for a given control are affected by language targets. A string presented in U.S. English might require drastically more space when translated into Farsi. Again, many controls support properties designed to overcome this design issue; setting the AutoSize property on a control to True automatically extends the client area of the control based on its contained text.

## Understanding the Role of UI Standards

Applications must also strive to adhere to any relevant standards associated with their look and feel. Some standards are documented for you by the platform “owner.” Microsoft, for example, has a set of UI design guidelines documented within MSDN. The book *Microsoft Windows User Experience*, published by Microsoft Press, is included in its entirety within MSDN. By tackling topics such as data-centered design, input basics, and design of graphic images, this book provides a structured baseline of UI design collateral for Windows application developers.

Design guidelines and UI standards are often specific to a given platform. The current look and feel expected from a Windows application trace primarily back to the “new” design that debuted with Windows 95. Windows XP further refined those expectations. Windows Vista and Windows 7 offered a new set of design principles and now, Windows 8 and Windows 10 offer up the most radical set of changes in recent history with their focus on the touch experience and Modern UI/Windows Store-style applications.

Visual Studio surfaces some of these design guidelines and standards to make it easy to develop conforming interfaces. For instance, default button heights match the recommended standard, and Visual Studio assists developers with standard control positioning relative to neighboring controls by displaying snaplines as you move controls on the form surface. We cover this topic more fully later in this chapter.

## De Facto Standards

Sometimes the influence of a particular application or suite of applications is felt heavily in the UI design realm. One example here is Microsoft Outlook. Various applications now in the wild mimic, for instance, the structure and layout of Microsoft Outlook even though they are not, per se, email applications. The Microsoft Outlook designers struck a vein of usability when they designed its primary form, and now other companies and developers have leveraged those themes in their own applications. A similar comment can be made about the appearance of the “ribbon” toolbar that debuted with Microsoft Office 2007.

Although there are limits, Visual Studio enables developers to achieve the same high-fidelity UIs used in Microsoft Office and other popular applications. In fact, if you look at the official Windows Forms website, you see demo applications written with Visual Studio showcasing how you can develop replicas of the Microsoft Outlook, Quicken, or even Microsoft Money facades. (Visit the Downloads page at http://www.windowsclient.net.)

## Planning the User Interface

Before you embark on the design process in Visual Studio, it is probably a decent idea to first draft a mock-up of the form’s general landscape. This can be a simple pen and paper sketch; what we are looking for is a simple, rough blueprint for the application.

As a sample scenario, consider a Windows Forms application written for Contoso customer service representatives. The application needs to expose a hierarchical list of orders placed with Contoso, and it should enable the reps to search on orders and edit data.

### Preliminary Design

A few basic components have been established as de facto standards for a Windows form: menus, toolbars, and status bars are all standard fare and can certainly be leveraged within this fictional order application.

Beyond those staples, you know that you need to list orders on the screen and provide for a region that shows order details. By borrowing liberally from an existing layout theme à la Microsoft Outlook, you might arrive at a tentative form layout plan like the one shown in Figure 20.1.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_996_0.png)

FIGURE 20.1 An initial layout plan.

It is important to pay some attention to the concept of resizing. How do the form's constituent controls respond relative to one another when a user resizes the form? What if a control element is resized because of a language change or a change in the underlying data? By fleshing out some of the resizing design intent now, you can save a mountain of work later. The prototype sketch in Figure 20.1 includes some simple text to remind you how to accommodate the different form regions during resizing.

### Creating a Form

Although there are many different ways of approaching form design, the starting point for all of them within Visual Studio is the Windows Forms Application project template. From the New Project dialog box, select this template, give the project an appropriate name, and click OK (see Figure 20.2).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_997_0.png)

FIGURE 20.2 Creating a new Windows Forms project.

### The Windows Forms Application Project Type

Windows Forms Application projects consist of a default form class and, in the case of C#, a default static Program class. After creating the project, you are immediately presented with a blank, default form opened in the Windows Forms Designer. For a refresher on the basic capabilities and components of the Windows Forms Designer, see Chapter 6, “Introducing the Editors and Designers.”

### Setting the Startup Form

Although the default project creates only a single form, you can add multiple forms at any time. This then raises the question of how to indicate at design time which form you initially want displayed at runtime (if any). There are two methods:

- For Visual Basic projects, the startup form is set using the Project Properties dialog box. The Startup Object drop-down in this dialog box contains a list of all valid form objects. You simply select the form you want launched on startup, and you’re all set.

- For Visual C# projects, a slightly more complex approach is needed. The notion of a C# startup object is simply any class that implements a Main() method. Within the body of the Main method, you need to place a line of code that passes in a form instance to the Application.Run method, like this: Application.Run(new OrderForm()). Assuming that you have a class that implements Main and code that calls Application.Run in that Main method, you can then select the specific startup object via the Project Properties dialog box. The Program class, which is created for you during the project creation process, already implements the Main method and by default runs the default form (Form1) on startup.
