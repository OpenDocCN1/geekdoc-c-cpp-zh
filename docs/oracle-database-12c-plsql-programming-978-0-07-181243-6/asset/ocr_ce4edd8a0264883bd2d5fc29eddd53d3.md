You can test the whole thing with the following anonymous block program:

```
SQL> BEGIN
2    dbms_output.put_line(gateway(2,2));
3    END;
4    /
```

The call to the gateway function passes in 2 s and gets back a 4.

# Serially Reusable Precompiler Directive

The SERIALLY_REUSABLE PRAGMA (precompiler directive or instruction) can only be used in a package context. You must use it in both the package specification and the body. This practice differs from the PRAGMA instructions covered in previous chapters for exceptions, functions, and procedures. The SERIALLY_REUSABLE PRAGMA is important when you want to share variables and cursors because it qualifies their starting state each time they're called.

The CONSTANT qualifier lets you designate variables as read-only and static variables. While not mentioned in earlier chapters, you can also designate any variable as a CONSTANT in any anonymous or named block. A constant can't be used as an assignment target in any package where it is defined. Constants become more important when you share them through package specifications.

![](bbox=[0.07, 0.445, 0.13, 0.49])

**NOTE**
You cannot use package variables as assignment targets when they're defined as constants. Any attempt to assign a value to a constant raises a PLS-00363 exception.

Package exceptions are helpful development tools because they can be referenced by other program units. All you need do to use a package exception in other programs is prepend the package name and component selector to the exception.

For example, you would declare an exception like

```
sample_exception EXCEPTION;
PRAGMA EXCEPTION_INIT(sample_exception, -20003);
```

Chapter 7 demonstrates how you can leverage exceptions. You declare them in packages just as you do in stand-alone functions and procedures, or anonymous blocks.

The section "System Reference Cursors" in Chapter 4 only discusses strongly and weakly typed reference cursors. There, the chapter covers strongly typed reference cursors as data types anchored to a catalog object, like a table or view. Package specifications let you share record type definitions with other PL/SQL blocks. This feature lets you share record types with other PL/SQL blocks and anchor reference cursors to package-defined record types.

The nested function definition also shows the potential for pipelined and cached result sets. You should remember to use a collection as the return type of pipelined functions. If you forget, the compilation cycle raises a PLS-00630 exception stating that you must return a supported collection.

![](bbox=[0.07, 0.845, 0.13, 0.89])

**NOTE**
The cached result set feature works for stand-alone (schema-level) functions but doesn't work for functions inside packages.