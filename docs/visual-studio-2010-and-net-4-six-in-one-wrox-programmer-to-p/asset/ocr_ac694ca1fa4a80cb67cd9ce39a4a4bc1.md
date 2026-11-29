checking. Instead, these invocations will get resolved at run-time with the help of Dynamic Language Run-time (DLR).

+   Named and optional parameters — Parameters in C# can be specified as optional, and, in member invocations, optional arguments can be omitted. Furthermore, any argument can be passed by parameter name.

+   COM-specific interoperability features — The language designers added a number of small features that, combined with the strength of dynamic lookup, further improved the programmer's interoperability experience.

+   Variance — .NET developers used to be constrained by the fact that an IEnumerable<object> could not be substituted with an IEnumerable<object>. Now, this substitution can be done! C# embraces type-safe covariance and contravariance. The common Base Class Library types (primarily generic collection interfaces) also have been updated to support this behavior.

Before diving into the details of these topics, let's take a look at a short example demonstrating issues that were not previously addressed properly in C#, but have been adequately handled in version 4.0.

# PAINS WITH INTEROPERABILITY

Before Visual Studio 2010 and .NET 4, using COM object hierarchies in C# were much more cumbersome than in Visual Basic or in macros. To demonstrate those annoying details that prevented C# from being coeval with Visual Basic in the COM interoperability field, let's build a simple application using Microsoft Excel and Word. The application displays the top ten processes by means of memory usage, creates an Excel chart, and inserts it into a Word document.

In this example, you will create two versions of this application. First, you'll use the programming style you would use with Visual Studio 2008 and C# 3.0, and then you will create it again with C# 4.0 syntax. Comparing the source code between the two, you'll be able to see the marvelous improvements C# 4.0 offers. You do not have to install Visual Studio 2008 on your machine, because you can produce both applications with Visual Studio 2010.

# Creating the PainWithOffice Application

Start Visual Studio 2010, create a new Console Application project, and name it PainWithOffice. Be sure that the target framework is .NET Framework 4, as shown in Figure 24-1; otherwise, the application will not run properly.