+   e. Titanium

Your code should resemble the following code example.

```
```csharp
namespace StressTest
{
    public enum Material
    {
        StainlessSteel,
        Aluminum,
        ReinforcedConcrete,
        Composite,
        Titanium
    }
}
...
```
```

+   4. Below the Material enumeration, define a new enumeration named CrossSection. The enumeration should have the following values:

+   a. IBeam
+   b. Box
+   c. ZShaped
+   d. CShaped

Your code should resemble the following code example.

```
```csharp
namespace StressTest
{
    ...
    public enum CrossSection
    {
        IBeam,
        Box,
        ZShaped,
        CShaped
    }
}
...
```
```

+   5. Below the CrossSection enumeration, define a new enumeration named TestResult. The enumeration should have the following values:

+   a. Pass