
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1025_0.png)

## FIGURE 20.31 Designing a user control.

## Embedding the User Control

Now that you have a completed design for your user control, the only remaining step is to embed the control into your primary form. If you compile the project, Visual Studio automatically recognizes the user control class and includes an entry for the control in the Toolbox. From there, you are just a drag and drop away from implementing the OrderDisplay control.

## Creating a Custom Control

Custom controls represent the ultimate in extensibility because they are built from scratch. As a result, they are relatively hard to develop because they require you to worry not only about functionality but also about every single aspect of the control’s visual appearance. Because the physical user interface of the custom control needs to be drawn 100% by custom code, a steep learning curve is associated with authoring a custom control.

Because much of the work that goes into creating a custom control is at the code level, we won’t try to tackle this subject with any useful degree of detail in this book. You should note, however, that the process starts the same way as with other control options: Visual Studio has a custom control project item template; adding this to your project gives you a baseline of code to start with. From there, it’s up to you.

## Note

The Paint event is where you place the code to draw your control's user interface. Although so-called “owner draw” controls can involve complex drawing code, the good news is that the Windows Forms Designer leverages whatever code you place in the Paint event to render the control at design time. This means that you can still rely on the Windows Forms Designer to provide you with a WYSIWYG experience even with custom controls.

## Summary

This chapter described the various design-time capabilities of the Windows Forms Designer tool. Windows Forms are a powerful presentation layer technology, and Visual Studio 2015 provides an array of tools for quickly building impressive, rich user interfaces based on this technology.

The role of the Windows Forms Designer, the Toolbox, and the Properties window were introduced in the context of delivering a modern, well-thought-out, standards-based user interface for a .NET Windows application. Using the tools documented here, you can wring the most out of your WinForm development experience.

## Chapter 21. Building WPF Applications

- The Windows Presentation Foundation Platform
- Introducing the WPF Designer
- Programming with WPF
- Building a Simple Image Viewer Application

With .NET 3.0, Microsoft delivered a brand-new set of technologies for powering the presentation layer in your applications: the Windows Presentation Foundation (WPF). WPF was designed from the ground up to leverage the strengths of both the Windows Forms development world and the web forms development world. At the same time, WPF attempts to overcome many of the obstacles that developers face when trying to build rich, compelling user interfaces that involve media and highly customized user interfaces and that exploit all the horsepower available in modern CPUs and graphics processors.

WPF is intended to be a unifying platform with built-in, first-class support for data binding, audio, video, and both 2D and 3D graphics. Because WPF likely represents a significant learning curve for both new and experienced developers, we spend some time up front in this chapter discussing the basics before diving into the real target: how to use the Visual Studio WPF Designer tool (previously known by its code name Cider) to build high-octane user interfaces for your Windows applications.

## The Windows Presentation Foundation Platform

WPF brings a lot of new concepts and new coding territory with it (and can represent a fairly significant learning curve for developers). But let’s take a brief look at the overall architecture of the WPF platform and then dissect the programming model.

Physically, WPF is implemented with a series of three assemblies:

- WindowsBase.dll
- PresentationFramework.dll
- PresentationCore.dll

Every presentation layer framework has to eventually paint pixels onto a screen, and WPF is no different. Implemented within its binaries is a composition and rendering engine that talks to your hardware through DirectX. In addition to the rendering layers, there is obviously a rich programming model that is implemented with deep support for things such as layout, containership (the capability for one element to contain another), and events/message dispatches. In short, it does all the heavy lifting to ensure that some complicated user interface scenarios can be rendered on the screen with enough performance to appeal to a wide range of solution scenarios.

Figure 21.1 shows the logical architecture of the various WPF components. The actual rendering “engine” is contained within the Media Integration Layer component; PresentationCore handles interop with the Media Integration Layer, and PresentationFramework contains all the other magic necessary to make WPF successful as an end-to-end platform such as layout, data binding, and event notifications.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1028_0.png)

FIGURE 21.1 WPF logical architecture.

## Note

Most of WPF itself is implemented in managed .NET code. The exception is the Media Integration Layer. When it comes to rendering the user interface (UI) to the screen, WPF needs to optimize for performance over nearly all other concerns; therefore, the Media Integration Layer is implemented as native code.

All these WPF components work in concert to deliver an impressive laundry list of improvements to the state of the art with regard to presentation layer design, construction, and runtime support with .NET. Here is a small sample:

- **Media**—WPF supports 2D and 3D graphics, as well as WMV, MPEG, and AVI video.
- **Data binding**—WPF was built from the start to fully support the entire spectrum of data-binding scenarios, up to and including LINQ and the Entity Framework.
- **Windows Forms interoperability**—WPF applications can host WinForms components and vice versa. This is comforting because it means developers won't need to abandon the hard-won knowledge that comes with programming WinForms for many years.
- **Document support**—WPF has several native constructs for building document-centric applications. For instance, there is a DocumentReader class for displaying fixed-format documents and a FlowDocumentReader class for displaying documents with a dynamic layout. Think of a newspaper article, for instance, that automatically repaginates while remaining true to the column structure.
- Animation—Developers can create storyboard-based animations and specify animation triggers and timers.
- Control “look and feel”—Controls in WPF have their appearance controlled by a template, which developers can replace or change to fully customize nearly every aspect of a control’s “chrome.”
- Text—There is rich typography support in WPF. Developers can manipulate a slew of font attributes (kerning; effects such as glow, drop-shadows, and motion blur; auto line spacing; and so on), and WPF developers can choose to have text rendered using ClearType technology or via two additional rendering modes introduced in WPF 4: aliased and grayscale.

During the initial beta cycles, Microsoft produced a series of prototype applications to showcase the new technologies in .NET 3.0, including WPF. Figure 21.2 shows a screenshot from one of those original prototypes (in this case, a healthcare application). Although a static shot like this doesn’t do the application much justice, you can get a good sense for the possibilities. The UI for this application would have been extremely difficult to implement using Windows Forms technology.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1029_0.png)

FIGURE 21.2 An early WPF-based healthcare application prototype.

For the most part, developers are free to not worry so much about the low-level architectural details of WPF; the programming model (and the tools which help us leverage that model) is where most developers will focus their energies.
