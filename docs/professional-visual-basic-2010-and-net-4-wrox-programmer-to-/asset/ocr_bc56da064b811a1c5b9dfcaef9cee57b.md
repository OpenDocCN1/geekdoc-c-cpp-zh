You can specify whether the resource file is supposed to be public or private in the assembly manifest. By default, the resource file is referenced as public. Here is an example of its use:

```
```
vbc.exe MyModule.vb /linkresource:MyResourceFile.res,private
```
```

You can shorten the /linkresource option to just /linkres.

# /resource

The /resource option enables you to reference managed resource objects. The referenced resource is then embedded in the assembly. You would do this in the following manner:

```
```
vbc.exe MyModule.vb /resource:MyResourceFile.res
```
```

Like the /linkresource option, you can specify whether the reference to the resource should be made either public or private. This is done as follows (the default is public):

```
```
vbc.exe MyModule.vb /resource:MyResourceFile.res,private
```
```

You can shorten the /resource option to just /res.

# /win32icon

Use this option to embed an .ico file (an image that is actually the application's icon) in the produced file, as shown in the following example:

```
```
vbc.exe MyModule.vb /win32Icon:MyIcon.ico
```
```

# /win32resource

This option enables you to embed a Win32 resource file into the produced file. Use as shown in the following example:

```
```
vbc.exe MyModule.vb /win32resource:MyResourceFile.res
```
```

# Code Generation

The following sections address options available for code generation.

# /debug[+:-]

By default, the Visual Basic compiler will not build objects with attached debugging information included in the generated object. Using the /debug option causes the compiler to place this information in the created output file. In addition, you can choose to debug full, which is the default, or to emit a PDB file only. The use of this option is shown here:

```
```
vbc.exe MyModule.vb /debug
vbc.exe MyModule.vb /debug:full
vbc.exe MyModule.vb /debug:pbonly
```
```

# /optimize[+:-]

If you go to your project's property page (found by right-clicking on the project in the Visual Studio Solution Explorer), you will see a page for compilation settings. From this page, you can make all sorts of compilation optimizations. To keep your command-line compiler from ignoring these instructions, set the /optimize flag in your compilation instructions:

```
```
vbc.exe MyModule.vb /optimize
```
```

By default, optimizations are turned off.

# /removeintchecks[+:-]

By default, the Visual Basic compiler checks all your integer calculations for any possible errors. Possible errors include division by zero or overflow situations. Using the /removeintchecks option causes the