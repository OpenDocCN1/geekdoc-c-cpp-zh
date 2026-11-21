![](bbox=[0.192, 0.071, 0.762, 0.312])

# Summary

This appendix has provided a brief introduction to using the DLR to integrate code written with scripting languages such as Ruby and Python into a C# application. The DLR provides an extensible model that can support any language or technology that has a binder. You can write a binder by using the types in the System.Dynamic namespace.

The C# language includes the dynamic type. When you declare a variable as dy-namic, C# type-checking is disabled for this variable. The DLR performs type-checking at runtime, dispatches method calls, and marshals data.