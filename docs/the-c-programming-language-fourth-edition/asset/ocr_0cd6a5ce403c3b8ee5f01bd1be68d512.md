A good comment states what a piece of code is supposed to do (the intent of the code), whereas the code (only) states what it does (in terms of how it does it). Preferably, a comment is expressed at a suitably high level of abstraction so that it is easy for a human to understand without delving into minute details.

My preference is for:

+   - A comment for each source file stating what the declarations in it have in common, references to manuals, the name of the programmer, general hints for maintenance, etc.

+   - A comment for each class, template, and namespace

+   - A comment for each nontrivial function stating its purpose, the algorithm used (unless it is obvious), and maybe something about the assumptions it makes about its environment

+   - A comment for each global and namespace variable and constant

+   - A few comments where the code is nonobvious and/or nonportable

+   - Very little else

For example:

```
//
```