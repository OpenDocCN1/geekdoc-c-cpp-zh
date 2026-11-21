objects written in one language to be used by objects written in another language as if they were written in the same language.

+   • **Common Language Specification (CLS):** CLS defines the rules for programming language features. These are the rules that a language must comply with in order to interoperate with other CLS-compliant programming languages.

+   • **Metadata:** The metadata is a structured way to represent information about a program structure that the CLI uses to locate and load classes at runtime.

+   • **Virtual Execution System (VES):** VES specifies how the runtime loads and executes CLI-compatible programs. VES provides the services needed to execute code, using the metadata to connect separately generated code at runtime. When the code is executed, the platform-specific VES compiles the CLI to the machine language according to the specific hardware and operating system.

The **Common Language Runtime (CLR)** is Microsoft's implementation of the CLI. As CLI now is a well-defined standard, it opens a path for additional implementation of CLI outside of Microsoft. The Mono project led by Xamarin is one such implementation. Mono is cross-platform and can be run on a variety of operating systems (such as Linux, Android, and iOS).

# ## Understanding Language Interoperability

> **Language interoperability** is a feature of .NET Framework that enables the code written in a programming language to interact with code written in a different programming language.

The .NET Framework provides support for language interoperability. Language interoperability means that code written in one programming language can be fully used by code written in a different programming language. As a result, .NET Framework developers can possibly write portions of their applications by using different programming languages. Developers can do their usual programming tasks (such as inheriting from a type, instantiating a type, or calling methods on a type) without concerning themselves with what language a type was written with.

Even tools such as debuggers and profilers do provide support for language interoperability. For example, when debugging a C# programmer, the Visual Studio debugger can step right into the code for a component that was written into Visual Basic.

When used effectively, language interoperability can help improve the development process. Developers can use the language of their choice and once the code is written, that language can be used across many applications without porting it over to a different language.

CLS specifies a set of rules that enables the code written in a programming language to inter-operate with the code written in other programming languages on the .NET Framework. If language interoperability is your requirement, you should use only CLS-compliant features of a programming language.

> Language interoperability is a run-time feature. You can't mix and match different programming languages as a single compilation unit. A compiler can only compile code written in one programming language. However, you can certainly have an assembly in which all code was written in C# interoperate with another assembly in which all code was written using Visual Basic. For the same reason, when you create a Visual Studio Project, you can use only one programming language in the project. It has to be compiled by a single language compiler. You can, of course, add references to other projects in which code was written in a different programming language.