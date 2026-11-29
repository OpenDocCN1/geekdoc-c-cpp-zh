
## TABLE 8-1: Functions of Left and Right Brain

| LEFT-BRAIN FUNCTIONS | RIGHT-BRAIN FUNCTIONS |
| :--- | :--- |
| Uses logic | Uses feeling |
| Detail oriented | "Big picture" oriented |
| Facts rule | Imagination rules |
| Words and language | Symbols and images |
| Present and past | Present and future |
| Math and science | Philosophy and religion |
| Can comprehend | Can "get it" (that is, meaning) |
| Knowing | Believes |
| Acknowledges | Appreciates |
| Order/pattern perception | Spatial perception |
| Knows object name | Knows object function |
| Reality based | Fantasy based |
| Forms strategies | Presents possibilities |
| Practical | Impetuous |
| Safe | Risk taking |

Source: http://www.viewzone.com/bicam.html

When looking at the way people think, scientists found that most people use one brain hemisphere a lot more than the other. Some are whole-brained in their thinking, but they are the minority.

If you accept that designers are right-brained and developers are left-brained, there is no wonder that members of the two professions have a hard time understanding each other. One reasons with logic, the other with feeling; one appreciates facts, the other possibilities; one looks at the details, the other at the big picture.

The car industry found out in the early twentieth century that you must merge form and function to be really successful. The car not only must work, but it must be a pleasure to drive, to look at, and to travel in. It is time for the software industry to follow the lead and get designers and developers to work together.

There are two Microsoft technologies that promise to bring forth this cooperation between designers and developers. WPF and Silverlight are both built from the ground up to allow for a never-before-seen level of designer-developer cooperation. Taking the old “separate presentation and functionality” software development mantra to a new level, Silverlight and WPF allow developers and designers to work separately. Developers ensure that data gets to the client and back to the server, and designers can independently create the data visualization and entry mechanisms for Homo Sapiens 1.0.

The rest of this chapter gives a quick overview of Silverlight and WPF. Because the basic concepts are almost the same for both technologies, Silverlight will be examined first. The second part of the chapter discusses the differences between Silverlight and WPF, and provides guidelines for choosing between the two. Finally, you will return to the designer-developer cooperation and learn about how these tools can help this cooperation become a reality.

## A NEW GENERATION OF PRESENTATION FRAMEWORKS

In 2001, Microsoft founder Bill Gates created a new team tasked with researching and developing a new presentation layer. .NET 1.0 wasn't even released at this point. At that time, there were at least four different, but overlapping, UI technologies within Microsoft: Windows Forms, GDI32, Visual Basic, and Internet Explorer's Trident rendering engine. The technology to be created by the new group was codenamed “Avalon.”

> You can learn more about the history and goals of Avalon in Chris Anderson’s book, Essential Windows Presentation Foundation (Reading, MA: Addison-Wesley, 2007).

The Avalon team aimed to merge the best of the web and the desktop, to integrate first-class multimedia with documents and UI, to streamline the designer-developer workflow, and to create a rich presentation platform that could utilize the increasing power of graphics hardware.

The first public appearance of Avalon was in 2003, at the Professional Developers Conference (PDC). Later, Avalon was renamed Windows Presentation Foundation (WPF), and it appeared in version 3.0 of the .NET Framework. WPF was still a novelty at the time. With limited (and buggy) support in Visual Studio 2005, and a nonexistent designer tool support, many were reluctant to climb the rather steep learning curve. Still, the most important thing was already there: a solid, well-thought-out architecture and foundation that could be built upon. The pillars of WPF are the Extensible Application Markup Language (XAML), graphics processing unit (GPU) rendering, a layout system, data binding, styling, templating, animations, media, and document handling. Together, these formed an amazing toolset for building the rich applications most developers didn’t even think they needed.

With the release of .NET Framework 3.5 and Visual Studio 2008, WPF gained some new features and performance enhancements, such as improved internationalization support and the capability to map two-dimensional elements onto a three-dimensional surface in an interactive manner.

However, the big feature push came with .NET Framework 3.5 SP1. Despite the Service Pack name, for WPF, this was more like a whole version step up. Client profile reduced the installation footprint to 25 MB for computers that didn't need the full .NET Framework. GPU-accelerated shaders allowed for interesting UI effects. DirectX integration allowed CAD software to have the context presented with Direct3D, as well as the controls and data display with WPF. An Office ribbon control was also added. Finally, Visual Studio 2008 could be used with WPF, as well as with Windows Forms.

In April 2007, Expression Blend 1.0 was released. Expression Blend (or simply “Blend”) was designed to be the tool for the intermediary — the integrator who gets data, behavior, and presentation together. Blend alienated a lot of developers with its “designer-ish” look and feel, but with versions 2 and 3, it became an invaluable tool for anyone seriously working with WPF or Silverlight. Blend was the first “big” Microsoft application created in WPF. The largest WPF application was probably Visual Studio 2010. The entire UI of Visual Studio 2010 is created in WPF. Many of the performance and feature enhancements in WPF 4 were driven by the need of the Visual Studio team.

In the meantime, WPF’s cousin, Silverlight (originally called WPF Everywhere, or WPF/E), began to take shape. The goal was to create a trimmed-down version of the Windows-only WPF, and take the same key principles over to the web, other operating systems, and devices.

Silverlight 1.0 was released in September 2007, and focused on media playback, utilizing some of the WPF XAML syntax, but programmatic via the browser’s JavaScript engine. The real revolution came with Silverlight 2.0, which launched one year later, in October 2008. In a mere 4 MB download, Silverlight 2.0 included a trimmed-down version of the full .NET Framework, dozens of controls, XAML and media support, deep zoom, and most of the WPF pillars mentioned previously.

Silverlight 3 came only nine months later, in July 2009, with H.264 video codec support, pixel shaders, limited GPU acceleration, perspective transform, out-of-browser support, touch support, and a brand new navigation framework, just to mention a few key enhancements. Silverlight is officially supported on Windows and Intel-based Mac OS X computers, in Firefox, Internet Explorer, and Safari.

Silverlight 4 launched in April 2010 (exactly 3 years after Silverlight 1 was introduced), and focuses on line-of-business (LOB) applications, media and advanced out-of-browser scenarios. A Linux version of Silverlight is also in the works. Novell’s Mono project is developing Moonlight, an Open Source version of Silverlight. However, Moonlight was lagging behind as of this writing, still not having released Moonlight 3, which promises Silverlight 3 compatibility.

WPF 4.0 brings a handful of enhancements to the table. The entire text stack has been replaced to make text faster to render, and be sharper, more legible. New controls (such as a Silverlight-compatible DataGrid, Calendar, and DatePicker) have been added. Silverlight’s Visual State Manager is now officially part of WPF. Touch and manipulation APIs to handle Windows 7’s new multitouch capabilities are borrowed from the Surface SDK. WPF also borrowed Silverlight 3’s GPU caching and layout rounding features, and added Pixel Shader 3 support.

Silverlight keeps running ahead with version 4. Out-of-browser applications get elevated support for Common Object Model (COM) interoperability, direct file access, and full network access. HTML hosting allows Silverlight applications to display HTML pages out-of-the-browser. Enhanced digital
