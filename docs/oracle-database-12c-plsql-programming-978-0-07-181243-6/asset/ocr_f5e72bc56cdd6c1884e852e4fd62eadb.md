has also narrowed the scope of invoker rights programs. By default, it now disallows inheritance of user privileges. You must override that default (ill advised) by granting either the INHERIT PRIVILEGES or INHERIT ANY PRIVILEGES privilege to the caller of the package to replicate the behavior of earlier Oracle Database releases. These Oracle Database security tools let you narrow privileges to targeted audiences.

You define (declare and implement) package-only scope functions and procedures in package bodies. Package-only scope functions and procedures can access anything in the package specification. They can also access anything declared before them in the package body. However, they don't know anything declared after them in the package body. This is true because PL/SQL uses a single-pass parser. Parsers place identifiers into a temporary name space as they read through the source code. A parser fails when identifiers are referenced before they are declared. This is why identifiers are declared in a certain order in PL/SQL declaration sections. Typically, you declare identifiers in the following order: data types, variables, exceptions, functions, and procedures.

The sequencing of identifiers solves many but not all problems with forward referencing (see the sidebar). Sometimes a component implementation requires access before another component exists. While you could shift the order of some components to fix this sequencing problem, it is often more effective to declare a forward-referencing stub, which declares a subroutine without implementing it. You can do this in any declaration block.

# Forward Referencing

The concept of forward referencing is rather straightforward. To use an analogy, after you arrive home from a conference, you can't send a text message to a new acquaintance from that conference if you didn't get their cell phone number. In the same vein, you can't call a function or procedure until you know its name and formal parameter list.

The following example, similar to one in Chapter 3, demonstrates that the local first procedure can't call the local second procedure until the second procedure has been declared, or placed in scope. The example is missing a forward-referencing stub or prototype for the second procedure, which means the first procedure doesn't know anything about the second procedure when it wants to call it.

```
SQL> DECLARE
  2   -- Placeholder for a forward-referencing stub.
  3   PROCEDURE first(pv_caller VARCHAR2) IS
  4   BEGIN
  5     dbms_output.put_line(""First"" called by [''||pv_caller||'']);
  6     second('First');
  7   END;
  8
  9   PROCEDURE second(pv_caller VARCHAR2) IS
 10   BEGIN
 11     dbms_output.put_line(""Second"" called by [''||pv_caller||'']);
 12   END;
 13
 14   BEGIN
 15     first('Main');
 16   END;
 17   /
```