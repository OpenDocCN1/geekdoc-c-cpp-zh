+   > /platform:itanium --- Compiles the program for an Itanium system

+   > /platform:anycpu --- Compiles the program so that it can be run on any CPU system. This is the default setting.

# /skdpath

This option enables you to specify the location of mscorlib.dll and Microsoft.VisualBasic.dll if they are located somewhere other than the default location. This setting is really meant to be used with the /netcf option, described earlier, and is used as follows:

```
vbc.exe /skdpath:"C:\Program Files\Microsoft Visual Studio 8
\CompactFrameworkSDK\v1.0.5000\Windows CE" MyModule.vb
```

# /utf8output[+:-]

By default, when you use the Visual Basic command-line compiler, it provide console output during the compilation process. However, in some international configurations, the console is expecting UTF-8 character encoding, and as a result no output is displayed. If your system is configured such that you need UTF-8 output, you'll want to include this flag with your compilation so that the compiler's console output is visible. The Visual Studio IDE does not use this since it controls it's internal console display.

# @<file>

This option allows you to embed the command-line settings into a text file which will be processed. If you have a compilation that you frequently perform, or one that is rather lengthy, you can instead create a .rsp file, a simple text file containing all the compilation instructions needed for the compilation process. Of course you can use an extension other than .rsp. Historically .rsp files were associated with response files used by linkers. Here is an example .rsp file:

```
# This is a comment
/target:exe
/out:MyCoolModule.exe
/lib:c:\MyResource\MyResourceFile.res
MyModule.vb
SomeOtherClassFile.vb
```

If you save this as MySettingsFile.rsp, then you can use it as shown in the following example:

```
vbc.exe @MySettingsFile.rsp
```

You can also specify multiple settings files:

```
vbc.exe @MySettingsFile.rsp @MyOtherResponseFile.rsp
```

# /vbruntime[+:-]

The /vbruntime option enables you compile the program with the Visual Basic runtime. Use it as follows:

```
vbc.exe MyModule.vb /vbruntime
```

You can also specify which runtime to use, as shown here:

```
vbc.exe MyModule.vb /vbruntime:Microsoft.VisualBasic.dll
```

# LOOKING AT THE VBC.RSP FILE

As stated earlier, the vbc .rsp file is used by default to indicate a set of standard libraries available to the compiler. When a compilation is being done, the Visual Basic compiler uses the vbc .rsp file for each compilation (unless you specify the /noconfig option). Inside this .rsp file is a list of compiler commands:

+   # this file contains command-line options that the VB
+   # command-line compiler (VBC) will process as part
+   # of every compilation, unless the /noconfig option