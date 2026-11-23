+   What you can configure using the XML base configuration files
+   How you can redirect a strongly named referenced assembly to a different version
+   How you can specify the directory of assemblies to find private assemblies in subdirectories and shared assemblies in common directories or on a server

# Configuration Categories

The configuration can be grouped into the following categories:

+   Startup settings — Enable you to specify the version of the required runtime. It’s possible that different versions of the runtime could be installed on the same system. The version of the runtime can be specified with the `<startup>` element.
+   Runtime settings — Enable you to specify how garbage collection is performed by the runtime and how the binding assemblies works. You can also specify the version policy and the code base with these settings. You take a more detailed look into the runtime settings later in this chapter.
+   WCF settings — Used to configure applications using WCF. You deal with these configurations in Chapter 43, “Windows Communication Foundation.”
+   Security settings — Covered in Chapter 22, configuration for cryptography and permissions is handled here.

These settings can be provided in three types of configuration files:

+   Application configuration files — Include specific settings for an application, such as binding information to assemblies, configuration for remote objects, and so on. Such a configuration file is placed into the same directory as the executable; it has the same name as the executable with a `.config` extension. ASP.NET configuration files are named `web.config`.
+   Machine configuration files — Used for system-wide configurations. You can also specify assembly binding and remoting configurations here. During a binding process, the machine configuration file is consulted before the application configuration file. The application configuration can override settings from the machine configuration. The application configuration file should be the preferred place for application-specific settings so that the machine configuration file remains smaller and more manageable. Machine configuration files are located at `runtime_install_path\config\Machine.config`.
+   Publisher policy files — Can be used by a component creator to specify that a shared assembly is compatible with older versions. If a new assembly version just fixes a bug of a shared component, it is not necessary to put application configuration files in every application directory that uses this component; the publisher can mark it as compatible by adding a publisher policy file instead. If the component doesn’t work with all applications, it is possible to override the publisher policy setting in an application configuration file. In contrast to the other configuration files, publisher policy files are stored in the GAC.

To understand how these configuration files are used, recall that how a client finds an assembly (also called *binding*) depends on whether the assembly is private or shared. Private assemblies must be in the directory of the application or a subdirectory thereof. A process called *probing* is used to find such an assembly. If the assembly doesn’t have a strong name, the version number is not used with probing.
Shared assemblies can be installed in the GAC or placed in a directory, on a network share, or on a website. You specify such a directory with the configuration of the `codeBase` shortly. The public key, version, and culture are all important aspects when binding to a shared assembly. The reference of the required assembly is recorded in the manifest of the client assembly, including the name, the version, and the public key token. All configuration files are checked to apply the correct version policy. The GAC and code bases specified in the configuration files are checked, followed by the application directories, and probing rules are then applied.