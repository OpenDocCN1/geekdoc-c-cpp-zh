6. The macro processor encounters `%local variY;`. It creates a local symbol table. The macro processor creates a macro variable `variY` in this table and assigns a null value to it. There are now two local symbol tables in existence.

| Global Symbol Table | Outer Local Symbol Table | Inner Local Symbol Table |
|---|---|---|
| variX zero | variX one | variY |

7. The macro processor encounters `%let variY=&variX;`. It checks the most recently created local table for `variX`. There is no such macro variable in that symbol table, so the macro processor then checks the other local symbol table. It retrieves the value `one` from that symbol table and substitutes the value into the `%LET` statement. Then the macro processor checks the most recently created local symbol table for a macro variable named `variY`. When it finds this macro variable, it assigns the value `one` to it.

| Global Symbol Table | Outer Local Symbol Table | Inner Local Symbol Table |
|---|---|---|
| variX zero | variX one | variY one |

8. The `Inner` macro finishes executing, and the local symbol table that was created within this macro is deleted. There is now only one local symbol table in existence.

| Global Symbol Table | Outer Local Symbol Table |
|---|---|
| variX zero | variX one |

9. The `Outer` macro finishes executing, and the local symbol table that was created within this macro is deleted. There are now no local symbol tables in existence. The global symbol table has not been changed since `variX` was created and was assigned a value of `zero`.

| Global Symbol Table |
|---|
| variX zero |

As you can see, each macro program in the example above has its own local symbol table that exists as long as the macro executes. When a macro finishes executing, its local symbol table and all of the local macro variables that are contained in that table are erased. The global symbol table and all of the global macro variables that are contained in it remain.

# The MPRINTNEST Option

The MPRINTNEST option allows the macro nesting information to be written to the SAS log in the MPRINT output. This has no effect on the MPRINT output that is sent to an external file.