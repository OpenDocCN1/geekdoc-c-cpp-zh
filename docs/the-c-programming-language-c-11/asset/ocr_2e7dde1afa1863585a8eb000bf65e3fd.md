Another advantage is that the **using-declaration** for **print()** prevents a user from (accidentally or deliberately) defining a nonstandard **print()** in the global scope. I consider nonlocal **using**-directives primarily a transition tool. I also use them for essential foundation libraries, such as the ISO C++ **standard** library (**std**). Most code referring to names from other namespaces can be expressed more clearly with explicit qualification and **using**-declarations.

The relationship between namespaces and linkage is described in §15.2.5.

# 14.5 Advice

+   [1] Use namespaces to express logical structure; §14.3.1.
+   [2] Place every nonlocal name, except **main()**, in some namespace; §14.3.1.
+   [3] Design a namespace so that you can conveniently use it without accidentally gaining access to unrelated namespaces; §14.3.3.
+   [4] Avoid very short names for namespaces; §14.4.2.
+   [5] If necessary, use namespace aliases to abbreviate long namespace names; §14.4.2.
+   [6] Avoid placing heavy notational burdens on users of your namespaces; §14.2.2, §14.2.3.
+   [7] Use separate namespaces for interfaces and implementations; §14.3.3.
+   [8] Use the **Namespace::member** notation when defining namespace members; §14.4.
+   [9] Use **inline** namespaces to support versioning; §14.4.6.
+   [10] Use **using**-directives for transition, for foundational libraries (such as **std**), or within a local scope; §14.4.9.
+   [11] Don't put a **using**-directive in a header file; §14.2.3.