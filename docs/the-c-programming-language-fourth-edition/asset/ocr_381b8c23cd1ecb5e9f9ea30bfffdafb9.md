Names must be in scope when used in a template definition or findable through argument-dependent lookup (ADL); §26.3, §26.3.5.

+   [6] Keep the binding context unchanged between instantiation points; §26.3.4.

+   [7] Avoid fully general templates that can be found by ADL; §26.3.6.

+   [8] Use concepts and/or static_assert to avoid using inappropriate templates; §26.3.6.

+   [9] Use using-declarations to limit the reach of ADL; §26.3.6.

+   [10] Qualify names from a template base class with -> or T:: as appropriate; §26.3.7.

# Templates and Hierarchies

> Euclid's and Beethoven's Fifth;
> knowing just one of them marks you as semi-educated.
> – Stan Kelley-Bootle

+   • Introduction

+   • Parameterization and Hierarchy

Generated Types; Template Conversions