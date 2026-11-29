
Visual Basic 1.0 was released at the Comdex World Trade show in Atlanta, Georgia, and it immediately became a great success.

## Visual Basic in the 1990s

Visual Basic was not only a single language, but also a development environment. To understand how the language advanced, you must understand the technological trends and context that influenced the evolution of both the language and the development environment.

The great success of the concept Visual Basic represented gave a spin for the product, and Microsoft released five major versions up until 1998. The next version, Visual Basic 2.0, was released in November 1992. It did not add new concepts to the language, but its programming environment was much easier to use than its predecessors, and its speed was improved. While Visual Basic 1.0 used static forms, 2.0 allowed instantiating them.

In November 1992, after creating a tool allowing Windows development for the masses, Microsoft released Microsoft Access 1.0 as another visual tool — for database development — and in May 1993 Access 1.1 was released that included the Access Basic programming language.

Visual Basic 3.0 was a new version that shipped with two editions, Standard and Professional. The main theme of this version released in July 1993 was database programming with the Microsoft Jet Database Engine. The engine was the same as the one used in Access 1.1, and, because it was included in the installation kit, Visual Basic 3.0 could read and write Access databases.

When Windows 95 (the first 32-bit version of the Windows operating system) was launched in August 1995, the next Visual Basic, version 4.0 (which was released in the same month as Windows 95) was ready to create both 32-bit and 16-bit applications. Having a development tool with the capability to create 32-bit programs was an important factor to the success of Windows 95.

Unfortunately, Visual Basic 4.0 had several releases and introduced some compatibility issues. While the previous releases had used VBX controls, Visual Basic 4.0 later started using OLE controls (that is, filenames ending with an .OCX extension). This version also took a turn toward object-oriented principles — it allowed created non-GUI classes to implement Component Object Model (COM) interfaces, and encapsulate data and functionality. Although it was a different kind of object orientation than .NET offers today, admittedly, it was an important step.

Visual Basic 5.0 released in February 1997 and became an exclusive 32-bit version ready to convert 16-bit Visual Basic 4.0 programs to the new platform. While the previous versions compiled and executed an intermediate code (P-code), this version had the capability to compile native Windows executable code. This new compilation model helped significantly in the performance of calculation-intensive applications.

Another main theme for version 5.0 was componentization. Developers could create business components (middleware layer components) running in Microsoft Transaction Server (MTS, later renamed to COM+), and started moving toward three-tier distributed applications. This version also had a free Control Creation Edition to develop ActiveX controls (OLE controls were renamed to ActiveX controls).

The last version of Visual Basic for the Windows 32-bit platform was version 6.0 released in June 1998. The language and the development environment were equipped with features to create real distributed, multi-tier enterprise applications with database support, as well as the capability to create COM+ middleware components, thick-client, and web UI. Figure 21-2 shows the project types developers could use with Visual Basic 6.0 out-of-the-box.

![](img/82380937858cf194794c233587bd3c1e_1027_0.png)

FIGURE 21-2: Project types in Visual Basic 6.0

To emphasize this new position of Visual Basic, in addition to the Standard and Professional editions, 6.0 had an Enterprise edition — which was a sort of alternative for the Java language and platform born in 1995.

Visual Basic 6.0 was long-lived product. Even today, there are business applications (with many COM+ components) developed with Visual Basic 6.0, which are still being used in production. Microsoft supported this application until March 2008, but the Enterprise edition still can be downloaded from MSDN.

## VISUAL BASIC IN THE .NET FRAMEWORK

After the release of Visual Basic 6.0, a long time passed before a new release of the language was announced. Meanwhile, Microsoft was working on its Common Object Run-time platform that was announced as the .NET Framework on July 2000 at Professional Developers Conference (PDC) held in Orlando, Florida. That PDC focused on the .NET Framework, and it spotlighted the new C# programming language. But it was clear that Visual Basic had a large camp of developers that Microsoft couldn't ignore.

When .NET Framework 1.0 was released as part of a pair with Visual Studio.NET in February 2002, the new Visual Basic 7.0 — called Visual Basic.NET — was born. This change for the programming language was at least as significant as the step from unstructured to structured BASIC in the mid-1980s.

## Design Goals and Debates

The most important goal of the Visual Basic language was to transform it to a real object-oriented (OO) language free from common programming flaws. While Microsoft communicated the pre-.NET versions as OO ones, only the encapsulation principle was fully implemented by Microsoft, while inheritance and polymorphism were very poor — object classes could implement COM interfaces.

The Common Type System (CTS) of the .NET Framework dictated the features language designers had to take into account. The real question was not which CTS features to implement, but rather which ones could be omitted from the language. In addition to this paradigm shift, another reasonable design goal was to change the language syntax and semantics with the best achievable level of backward compatibility.

The design resulted in a language that was not backward compatible with the previous versions. It contained significant breaking changes. While method bodies had the same structure and instructions (of course, a few new instructions were added, such as the ones supporting structured exception handling), other structures like namespaces and type nesting were totally unusual for Visual Basic developers.

Within a few months after the release, a rift developed within the developer community. Many developers saw Visual Basic.NET was a new language, because the language had been decorated with unusual things that had been tuned for .NET. Companies with relatively small Visual Basic codebase were weighing whether to learn the new Visual Basic version, or to change to C#. Many of them decided to learn C#. Despite the debates surrounding Visual Basic.NET, the last eight years have seen Visual Basic become a modern multi-paradigm language successfully used by a large community for developing applications with the .NET Framework.

## Visual Basic .NET (7.0) and .NET 2003 (7.1)

Microsoft's opinion in the debate on whether or not Visual Basic .NET was a new language can be clearly seen from the continuous version number (7.0) it used. The next language release (7.1) that is often used as Visual Basic .NET 2003 (or simply Visual Basic 2003) did not change the language.

The new language became a bit more verbose than its pre-.NET versions. If you wanted to implement a simple “Hello User” application that displayed a user name typed in a TextBox (as shown in Figure 21-3), you had to use the following code with Visual Basic.NET (2003):

![](img/82380937858cf194794c233587bd3c1e_1028_0.png)

FIGURE 21-3: “Hello User” application UI

```
Public Class Form1
    Private Sub CommandBtn_Click(ByVal sender As System.Object,
        ByVal e As System.EventArgs) _
        Handles CommandBtn.Click
        WelcomeLabel.Text = "Welcome, " & NameBox.Text & "!"
    End Sub
End Class
```

With Visual Basic 6.0 you had a thinner surrounding for the statement setting the label text:

```
Private Sub CommandBtn_Click()
    WelcomeLabel.Caption = "Welcome, " & NameBox.Text & "!"
End Sub
```

If you compare the two code snippets, you can see a few things that characterize the .NET version:

- The .NET event mechanism is used, and it allows you to pass event arguments.
- Events and related response methods are no longer connected by names.
- Forms are explicit classes.
- The Caption property of a label was renamed to Text in .NET.
