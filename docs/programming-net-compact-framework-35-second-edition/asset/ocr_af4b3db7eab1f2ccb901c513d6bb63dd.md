variations—you must choose, for example, between 32-bit and 64-bit integers—but the three types are what are supported.

Developers who are completely new to the registry might benefit from drilling into the registry using one of several registry editing tools. Desktop versions of Windows come equipped with a registry editor named regedit.exe. Visual Studio ships with the Remote Registry Editor, which can be used to view both the desktop as well as device registries.

# 5.3.1 Opening and Creating Registry Keys

To access data in the registry, you start by opening (or creating) a registry key for a specifically named registry node. Once a key is open, you can read or write multiple named values on that node. When done, you must close the key—using a method named Close—to allow changes to be saved.

Programming for the registry in managed code, like all managed-code programming, requires access to a specific assembly and namespace. The assembly, mscorlib.dll, is among the default assemblies provided for you by the new project wizard. The required namespace, however, is not among the defaults. You must manually add a reference to the following namespace:

```
using Microsoft.Win32;
```

Two Compact Framework classes provide all that you need to access the registry: RegistryKey provides static methods for creating (or opening) nodes in the registry hierarchy, and the Registry class provides the methods for reading and modifying the key/value pairs on a specific node. Looked at another way, the Registry class gives you access to objects in the left pane of a typical registry editor. Once a key is opened, the RegistryKey class provides methods for accessing objects in the registry editor’s right pane.

There are several ways to open a registry key. Table 5.6 summarizes the static members of the Registry class which create a key for the root of each of the registry’s hierarchies. Each method returns a RegistryKey object.

TABLE 5.6: Registry Methods for Creating or Opening Registry Keys

| Static Method | Root Node Opened |
|---|---|
| ClassesRoot() | HKEY_CLASSES_ROOT |
| CurrentConfig() | HKEY_CURRENT_CONFIG |