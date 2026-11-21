![](bbox=[0.19, 0.07, 0.76, 0.31])

# Summary

This appendix has provided a brief introduction to using the DLR to integrate code written with scripting languages such as Ruby and Python into a C# application. The DLR provides an extensible model that can support any language or technology that has a binder. You can write a binder by using the types in the System.Dynamic namespace.

The C# language includes the dynamic type. When you declare a variable as dy-namic, C# type-checking is disabled for this variable. The DLR performs type-checking at runtime, dispatches method calls, and marshals data.