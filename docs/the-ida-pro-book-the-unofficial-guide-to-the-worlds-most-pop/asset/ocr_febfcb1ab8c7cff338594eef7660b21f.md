tools (used by Hex-Rays) support the specification of alternate stubs using *.def* files. The SDK includes `<SDKDIR>\module\def.def` for your use if you happen to be using Borland tools. The GNU and Microsoft linkers both support *.def* files (albeit with a slightly different syntax); however, neither supports the specification of alternate MS-DOS stubs, which clearly poses a problem if you are using one of these compilers.

Assuming for a moment that you do manage to build your processor module with the SDK-supplied custom MS-DOS stub, you must still insert the processor description comment into the processor binary. This is the purpose of the `<SDKDIR>\bin\mkidp.exe` utility. You may add a description to a processor using the following syntax to invoke *mkidp*:

```
```
$ mkidp module description
```
```

Here, *module* is the path to your processor module, while *description* is a textual description of your module in the following form:

```
```
Long module name:short module name
```
```

To add a description to our Python processor module, we might use the following command line:

```
```
$ ../mkidp procs/python.w32 "Python Bytecode:python"
```
```

The *mkidp* utility attempts to insert the supplied description into the named module at an offset of 128 bytes into the file, in space that lies between the MS-DOS stub and the PE header, assuming such space exists. If there is not enough space because the PE header is too close to the end of the MS-DOS stub, you will receive the following error message:

```
```
mkidp: too long processor description
```
```

Things become more dependent on your tools at this point, because processors built with the Microsoft linker will have enough space available to insert a description, while processors built using the GNU linker will not.

In order to clear up the confusion in our minds and allow us to use either Microsoft or GNU tools, we developed a utility that we call *fix_proc*, which is available in the Chapter 19 section of the book’s website. The *fix_proc* utility uses the same command-line syntax as *mkidp*, but it provides additional behavior that allows it to insert a processor description into processor modules built with most compilers. When *fix_proc* is executed, it replaces a processor’s existing MS-DOS stub with the stub supplied with the SDK (thus eliminating the need to use *.def* files in the build process). At the same time, *fix_proc* performs the necessary actions to relocate the processor’s PE headers to create sufficient space to hold the processor-description string, before ultimately inserting the description string into the proper location within the processor binary. We use *fix_proc* as a replacement for *mkidp* in performing the required postprocessing steps on processor modules.