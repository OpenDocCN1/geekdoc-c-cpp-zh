# Q23. What is the meaning of individual accessibility levels?

Each member of a namespace or a type will always be visible to other members within the same scope. Accessibility levels are used to specify who else can see (and access) these members outside their own scope.

Namespaces can only contain types (classes, structs, interfaces, enums and delegates). Only two different accessibility levels are supported for members inside namespaces:

**Internal** members are only visible within their own assembly, i.e. their own compilation unit: library (dll) or executable (exe).

**Public** members don't have this restriction: they are also visible from other assemblies which must of course reference their assembly to access them.

```
namespace SampleTypes
{
    public class ExternallyVisibleType
    {
```