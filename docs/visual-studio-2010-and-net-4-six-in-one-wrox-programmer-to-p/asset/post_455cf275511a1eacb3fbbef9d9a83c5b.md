
## SUMMARY

.NET Framework 4.0 contains fundamental enhancements to the core functionality related to the preceding version. In this chapter, you learned about those features that you can use independently of whether you are using Windows Forms, ASP.NET, WPF, WF, WCF, Silverlight, or any other .NET technology.

After almost five years, .NET 4 ships with a new CLR that has important new core improvements. In CLR 4.0, a native process is able to host more CLR versions side-by-side. .NET 4 supports deploying applications accessing COM objects without deploying PIAs, and it is possible through a new CLR feature called type equivalence.

.NET 4 has a set of services that add dynamic programming capabilities to the CLR, and allow interoperation between .NET objects and dynamic languages. DLR allows dynamically typed languages like Python and Ruby to run on top of the CLR. DLR is also the base of the new dynamic features in C# and Visual Basic.

The many-core shift (using CPUs with multiple cores) has already happened. However, today, software is the weakest link, because most applications are designed to run sequentially. Microsoft provides a great technology in .NET 4 that efficiently targets issues coming from the use of multiple CPU cores. Instead of the sophisticating in threading models, or automating parallelism, and hiding it from developers, this uses a declarative approach built on TPL. It allows developers to explicitly declare that certain parts of their program can be executed in parallel. The platform takes care of the implementation.

Now, LINQ is also multi-core enabled. PLINQ queries can use all CPUs in your computer concurrently to execute in-memory queries that were previously carried out sequentially.

Modern software architecture uses the concept of contracts to describe responsibilities of components and communication through boundaries. The most frequently used .NET programming languages (such as C# and Visual Basic) do not give you tools beyond type and interface definitions. Code contracts in .NET 4 provide a contract library to describe preconditions, postconditions, and object invariants. Related tools allow you static code analysis, contract document generation, and instrumenting your code with run-time contract checks.

The MEF ships with .NET 4. This new technology helps you to shift statically compiled applications into dynamically composed ones. You can signify your components that export services offered to other parts, and sign the intention to use imported services provided by other parts or a host application. MEF uses the concept of a composition container that makes the matching among your parts in run-time. With MEF, you can easily implement scenarios where parts of your applications or services can be easily changed without following the “remove/reinstall” deployment pattern.

In Chapter 11, you will learn about the enhancements of the .NET Workflow Framework (WF 4.0), which is not just an updated version of WF 3.5, but has been totally redesigned and rewritten.

## Enhancements to the .NET Workflow Framework

In the “good old days” of application programming, the imperative approach ruled the world of software development. Today, you can find a number of other paradigms as replacements (or augmentations) to the traditional imperative model. The .NET family of languages is moving toward functional programming support (not only F#, but also C# and Visual Basic). The .NET run-time supports the declarative approach from the beginning — just think about attributes decorating types, members, and parameters. There are also several tools helping developers to apply aspect-oriented programming.

From the release of .NET 3.0 in 2006, workflow-based development appeared in the palette of paradigms supported by the framework — and, of course, by Visual Studio. The Windows Workflow Foundation (WF) was the run-time library that put workflows into the hands of developers. In contrast to the traditional imperative approach, this new paradigm manages work coordination and operations differently:

- Workflows use a declarative model of writing applications by linking together building blocks called *activities* rather than line-by-line coding.
- Workflows usually have a visual counterpart that allows a flowchart-like description of their logic.
- Instead of keeping units of work in memory, workflows can handle long-running work by persisting themselves to a durable storage (such as a database) when idle, and by loading them again once there is some work to be performed.
- Business rules for workflows can be defined separately from other code (infrastructure code, UI code, and so on), making it easier to modify them.

Since its first release, WF went through a number of essential changes. The new version (Workflow Foundation 4.0, or simply WF 4.0) saw enormous changes relative to the previous versions — actually, it was totally redesigned and rewritten.

There are so many great things in WF 4.0 that there is no reason to focus only on new features. This chapter provides a detailed overview about the new workflow framework, and points out the main differences when treating concrete features. This overview covers the following topics:

- An introduction to WF 4.0 — You will learn about the basics of the new workflow designer workspace in the IDE. To experience a few activities and the use of this new design surface, you will build a simple workflow using input and output arguments.
- Flowcharts and coded workflows — While WF 3.5 offered sequential and state machine workflows, WF 4.0 uses only one kind of workflow. However, with the Flowchart activity, you can create flowchart-like workflows where you can create a flow of activities by connecting elements. This section of the chapter introduces you to this feature, and also teaches you how to create workflows from code.
- Workflow architecture — In this section of the chapter, you learn about the essential concepts behind WF 4.0, such as workflow instances, hosts, activities, and extensions. This section also helps you understand the major differences between WF 3.5 and WF 4.0 programming models.
- Workflow activity library — You will learn about 40 built-in activities shipped with .NET 4. Most of them are totally new, while others already existed in WF 3.0 and WF 3.5. In this section, you’ll see an overview of all WF 4.0 built-in activities.
- Using the compensation transaction model — In this section, you will create a sample application to learn about the transaction and error-handling activities of WF 4.0.
- Persistence and human interactions — Many workflows implement human interactions, such as providing additional data or making decisions. In this section, you learn about the features of WF 4.0 used to manage these interactions with the help of persistence.
- Workflow services — WF 4.0 leverages Windows Communication Foundation (WCF) features, and provides a great design-time and run-time support for web service based workflows. In this section, you learn the basics of creating and using workflow services.

### AN INTRODUCTION TO WF 4.0

With the multi-targeting feature of Visual Studio, you can create not only WF 4.0 applications, but also WF 3.0 or WF 3.5 workflows. WF 4.0 is a completely new design; it has been totally rewritten. However, you can still take advantage of your knowledge of previous versions of WF (including concepts), but you cannot directly use code from applications with versions prior to WF 4.0.

The primary concept (that is, you can assemble a workflow from building blocks called activities) has not changed, but designers, tools, and the internal architecture have been improved significantly.

If you have WF 3.0 or WF 3.5 code, you can still maintain that code in Visual Studio 2010, but WF 3.0 and 3.5 activities (and other services) are not interchangeable with WF 4.0. If you have
