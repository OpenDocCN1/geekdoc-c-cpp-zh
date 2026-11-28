Standard 2.0 but were excluded as 'too hard' to implement across all runtimes. It is therefore not expected that compatibility will significantly increase with future .NET Standard versions.

| Compatible packages (68 %) | | Incompatible packages (32 %) | |
|---|---|---|---|
| .NET framework (56 %) | PCL .NET Standard (12 %) | Unsupported application models (20 %) | Missing APIs (12 %) |

Table 2: Assembly compatibility in NuGet

A small number of API compatible libraries from the above analysis (less than 7%) used P/Invoke to call into native libraries.Although these assemblies can be used from .NET Standard, they will only work on Windows (when referenced from the .NET framework or .NET Core applications) but will fail on other operating systems because they depend on native binaries.