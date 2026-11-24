# ASP.NET Configuration

> Computers are useless. They can only give you answers.
> — Pablo Picasso

The .NET Framework defines a tailor-made, XML-based API to access configuration files and, in doing so, forces developers to adopt a common, rich, and predefined schema for storing application settings. In the more general context of the .NET configuration scheme, ASP.NET applications enjoy specific features such as a hierarchical configuration scheme that allows settings inheritance and overriding at various levels: machine, application, or specific directories.

Configuration files are typically created offline or during the development of the application. They are deployed with the application and can be changed at any time by administrators. Changes to such critical files are promptly detected by the ASP.NET runtime, Internet Information Services (IIS), or both, and they typically cause a restart of the worker process. ASP.NET pages can use the classes in the System.Configuration namespace to read from, and to write to, configuration files.

In this chapter, I’ll specifically delve into the ASP.NET configuration machinery. You’ll see how to fine-tune the ASP.NET runtime and review the whole collection of parameters you can set for an individual application.

# The ASP.NET Configuration Hierarchy

Configuration files are standard XML files that rigorously follow a given schema. The schema defines all possible settings for machine and application files. Configuration in ASP.NET is hierarchical by nature and is based on a unique, machine-specific file known as the machine.config file plus a number of web.config files. The syntax of machine.config and web.config files is identical.