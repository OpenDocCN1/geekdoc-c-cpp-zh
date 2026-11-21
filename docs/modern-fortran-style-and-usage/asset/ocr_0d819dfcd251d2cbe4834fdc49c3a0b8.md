Note that the `save` attribute was not explicitly specified; the variables `debug.state` and `debug.level` both possess this attribute by virtue of their being initialized in their declarations.

A stipulation in the standard pertaining to modules is that the module-scope variables within them are allowed to become undefined when no module or procedure using their containing module (for example, via a `use` statement) is active. To ensure that the contents of such a module does not inadvertently go out of scope, the module should either be used in the main program, or the `save` attribute should be specified for the entire module, accomplished using a simple `save` statement. The Fortran 2008 standard specifies that module-scope variables possess the `save` attribute by default (see Rule 75).

# **48. Include a default `private` statement in the specification section of all modules. Provide either `public` or `read-only` access to module entities on an as-needed basis.**

The default access for entities in modules is `public`. It is preferable to limit access to only those items that other program units need via use association. This is done by either listing them in `public` or `protected` statements or by specifying one of these two attributes in definitions such as derived-type definitions. Provide this access solely to those entities that are defined in the module. This reduces the possibilities of naming conflicts with items in other modules. Use this rule and the rule of using the `only` option to maintain strict control over access to all module entities (see Rules 49 and 135).

Here are skeleton outlines of three modules:

```
module A.mod
  implicit none
  private
  public :: Proc.a1
  contains
    subroutine Proc.a1 (arg.a1)
      real, intent (in out) :: arg.a1
      ...
    end subroutine Proc.a1
    ...
end module A.mod
```

```
module B.mod
  use A.mod, only : Proc.a1
  implicit none
  private
  public :: Proc.b1
  contains
    subroutine Proc.b1 (arg.b1)
      real, intent (in out) :: arg.b1
      ...
      call Proc.a1 (arg.b1)
```