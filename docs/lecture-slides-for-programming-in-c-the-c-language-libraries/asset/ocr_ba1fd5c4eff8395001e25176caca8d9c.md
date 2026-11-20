# # Inline Variables

+   - inline variable: variable that may be defined in multiple translation units as long as all definitions are identical

+   - potential for multiple definitions avoided by having linker simply choose one of identical definitions and discard others (if more than one exists)

+   - can request that variable be made inline by including **inline** qualifier in variable declaration

+   - inline variable must have static storage duration (e.g., static class member or namespace-scope variable)

+   - inline variable typically used to allow definition of variable to be placed in header file without danger of multiple definitions

+   - inline variable has same address in all translation units