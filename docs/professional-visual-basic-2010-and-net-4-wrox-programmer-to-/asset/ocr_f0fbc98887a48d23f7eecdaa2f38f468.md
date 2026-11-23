/target:module — Produces a module
/target:win exe — Produces a Windows program

You can also use a short form of this by just using /t:exe, /t:library, /t:module, or /t:win exe.

# Input Files

The following sections explain the input files.

# /addmodule

This option is not available to Visual Studio, but is possible when using the Visual Basic compiler. Using /addmodule enables you to add a .netmodule file to the resulting output of the compiler. In the following example the MyOtherModule.netmodule is a filename. You can append one or more module files. Module files aren't quite the same as an assembly, in that they are specifically compiled using the /target:module option which creates a netmodule file appropriate for inclusion as part of other compilations. An example of using /addmodule would look something similar to the following construction:

```
vbc.exe MyModule.vb /addmodule:MyOtherModule.netmodule
```

# /link

This enables you to reference metadata from the specified interop assembly. Since .NET 4 supports the no Primary Interop Assembly (PIA) feature, you need to link in the appropriate interop assemblies at compilation time. Use this option to link the PIA metadata into the assembly during compiling so that the associated Interop Assembly isn't required at deployment. It can be abbreviated as /l.

```
vbc.exe MyModule.vb /l:COMponent.dll
```

# /recurse

The /recurse option tells the compiler to compile all the specified files within a specified directory. Also included will be all child directories of the directory specified. Here is one example of using /recurse:

```
vbc.exe /target:library /out:MyComponent.dll /recurse:MyApplication\Classes\*.vb
```

This command takes all of the .vb files from the MyApplication/Classes directory and its subdirectories and creates a DLL called MyComponent.dll.

# /reference

The /reference option enables you to make references to other assemblies in the compilation process. Use it as follows:

```
vbc.exe MyModule.vb /reference:MyAssembly.dll
```

You can also shorten the command option by using just /r:

```
vbc.exe MyModule.vb /r:MyAssembly.dll
```

You can make a reference to multiple assemblies by separating them with a comma:

```
vbc.exe MyModule.vb /reference:MyAssembly.dll, MyOtherAssembly.dll
```

# Resources

The following sections elaborate on the resources in the compiler.

# /linkresource

Instead of embedding resources directly in the generated output file (such as with the /resource option), the /linkresource option enables you to create the connection between your output file and the resources that they require. You would use this option in the following manner:

```
vbc.exe MyModule.vb /linkresource:MyResourceFile.res
```