![](bbox=[0.115, 0.085, 0.885, 0.435])

# FIGURE 34-3

In the pane on the left of Figure 34-3, you can see the namespaces, type, and method information in a layout similar to ILDasm. Double-clicking a method opens the Disassembler pane on the right, which displays the contents of that method in the language specified in the toolbar. In this case, you can see the C# code that generates the magic number, which is almost identical to the original code.

> > **NOTE**
> > When using JustDecompile, you may notice that some of the .NET Framework base class library assemblies are listed, such as System, System.Data, and System.Web. Because obfuscation has not been applied to these assemblies, they can be decompiled just as easily using JustDecompile. However, Microsoft has moved large portions of the actual .NET Framework (a subset known as the CoreCLR) into open source, which means you can browse the original source code of these assemblies including the inline comments.

If the generation of the magic number were a real secret on which your