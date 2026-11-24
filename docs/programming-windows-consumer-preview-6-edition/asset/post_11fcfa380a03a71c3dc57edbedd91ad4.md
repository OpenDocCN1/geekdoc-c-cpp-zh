
Windows since its very first release in 1985, but many old-time Windows users are wondering about the wisdom of bringing a touch-based interface tailored for smartphones and tablets to the mainstream desktop.

I suppose that *Programming Windows* could only be persuaded to emerge from semi-retirement with an exciting and controversial new user interface on Windows and an API and programming language suited to its modern aspirations.

## Behind the Scenes

This book exists only because Ben Ryan and Devon Musgrave at Microsoft Press developed an interesting way to release early content to the developer community and get advance sales of the final book simultaneously. We are all quite eager to see the results of this experiment.

Part of the job duties of Devon and my technical reviewer Marc Young is to protect me from embarrassment by identifying blunders in my prose and code, and I thank them both for finding quite a few. Thanks also to Andrew Whitechapel for giving me feedback on the C++ sample code.

The errors that remain in these chapters are my own fault, of course. I'll try to identify the worst ones on my website at www.charlespetzold.com/pws. And also give me feedback about pacing and the order that I cover material in these early chapters with an email to cp@charlespetzold.com.

Finally, I want to thank my wife Deirdre Sinnott for love and support and the necessary adjustments to our lives that writing a book inevitably entails.

Charles Petzold
New York City
May 1, 2012

## Errata & Book Support

We've made every effort to ensure the accuracy of this book and its companion content. Any errors that have been reported since this book was published are listed on our Microsoft Press site at oreilly.com. Search for the book at http://microsoftpress.oreilly.com, and then click the "View/Submit Errata" link. If you find an error that is not already listed, you can report it to us through the same page.

If you need additional support, email Microsoft Press Book Support at mspinput@microsoft.com.

Please note that product support for Microsoft software is not offered through the addresses above.

## We Want to Hear from You

At Microsoft Press, your satisfaction is our top priority, and your feedback our most valuable asset. Please tell us what you think of this book at http://www.microsoft.com/learning/booksurvey

The survey is short, and we read every one of your comments and ideas. Thanks in advance for your input!

## Stay in Touch

Let's keep the conversation going! We're on Twitter: http://twitter.com/MicrosoftPress

## Chapter 1

### Markup and Code

Ever since the publication of Brian Kernighan and Dennis Ritchie's classic book *The C Programming Language* (Prentice Hall, 1978), it has been customary for programming tutorials to begin with a simple program that displays a short text string such as “hello, world.” Let’s create a few similar programs for Windows 8, and let’s do it in what’s referred to as “Metro style.”

I’ll assume you have the Windows 8 Consumer Preview installed with the development tools and software development kit, specifically Microsoft Visual Studio 11 Express Beta for Windows 8, which hereafter I’ll simply refer to as Visual Studio.

Launch Visual Studio from the Windows 8 start screen, and let’s get coding.

### The First Project

On the opening screen in Visual Studio, the Get Started tab should already be selected. Over at the right you’ll see a New Project option. Click that item, or select New Project from the File menu.

When the New Project dialog box comes up, select Templates in the left panel, then Visual C#, and Windows Metro Style. From the list of available templates in the central area, select Blank Application. Towards the bottom of the dialog box, type a project name in the Name field: **Hello**, for example. Let the Solution Name be the same. Use the Browse button to select a directory location for this project, and click OK. (I’ll generally use mouse terminology such as “click” when referring to Visual Studio, but I’ll switch to touch terminology such as “tap” for the applications you’ll be creating. A version of Visual Studio that is optimized for touch is probably at least a few years away.)

Visual Studio creates a solution named Hello and a project within that solution named Hello, as well as a bunch of files in the Hello project. These files are listed in the Solution Explorer on the far right of the Visual Studio screen. Every Visual Studio solution has at least one project, but a solution might contain additional application projects and library projects.

The list of files for this project includes one called BlankPage.xaml, and if you click the little arrowhead next to that file, you’ll see a file named BlankPage.xaml.cs indented underneath BlankPage.xaml:

![](img/6954614f8f991964a7238f0df4510617_15_0.png)

You can view either of these two files by double-clicking the file name or by right-clicking the file name and choosing Open.

The BlankPage.xaml and BlankPage.xaml.cs files are linked in the Solution Explorer because they both contribute to the definition of a class named BlankPage. For a simple program like Hello, this BlankPage class defines all the visuals and user interface for the application. As the class name implies, the visuals are initially "blank," but they won't be for long.

Despite its funny file name, BlankPage.xaml.cs definitely has a .cs extension, which stands for "C Sharp." Stripped of all its comments, the skeleton BlankPage.xaml.cs file contains C# code that looks like this:

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

namespace Hello
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();
        }

        protected override void OnNavigatedTo(NavigationEventArgs e)
        {
        }
    }
}
```

The file is dominated by *using* directives for all the namespaces that you are anticipated to need. You'll discover that most BlankPage.xaml.cs files don't require all these namespace names and many others require some additional namespaces.

These namespaces fall into two general categories based on the first word in the name:

- System.* .NET for Metro style applications
- Windows.* Windows Runtime (or WinRT)

As suggested by the list of *using* directives, namespaces that begin with Windows.UI.Xaml play a major role in the Windows Runtime.

Following the *using* directives, this BlankPage.xaml.cs file defines a namespace named *Hello* (the same as the project name) and a class named *BlankPage* that derives from *Page*, a class that is part of the Windows Runtime.

The documentation of the Windows 8 API is organized by namespace, so if you want to locate the documentation of the *Page* class, knowing the namespace where it's defined is useful. Let the mouse pointer hover over the name *Page* in the BlankPage.xaml.cs source code, and you'll discover that *Page* is in the Windows.UI.Xaml.Controls namespace.

The constructor of the *BlankPage* class calls an *InitializeComponent* method (which I'll discuss shortly), and the class also contains an override of a method named *OnNavigatedTo*. Metro style applications often have a page-navigation structure somewhat like a website, and hence they often consist of multiple classes that derive from *Page*. For navigational purposes, *Page* defines virtual methods named *OnNavigatingFrom*, *OnNavigatedFrom*, and *OnNavigatedTo*. The override of *OnNavigatedTo* is a convenient place to perform initialization when the page becomes active. But that's for later; most of the programs in the early chapters of this book will have only one page. I'll tend to refer to an application's "page" more than its "window." There is still a window underneath the application, but it doesn't play nearly as large a role as the page.

Notice the *partial* keyword on the *BlankPage* class definition. This keyword usually means that the class definition is continued in another C# source code file. In reality (as you'll see), that's exactly the case. Conceptually, however, the missing part of the *BlankPage* class is not another C# code file but the BlankPage.xaml file:

```xml
<Page
    x:Class="Hello.BlankPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:Hello"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d">

    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
</Grid>
```
