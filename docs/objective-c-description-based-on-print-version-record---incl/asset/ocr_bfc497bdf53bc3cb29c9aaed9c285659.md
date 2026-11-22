+   4. Save main.m.

+   5. If you're using Linux, UNIX, or Windows, create a makefile named GNUmakefile as shown in Listing 8.29.

+   6. Run the main.m protocols program.
+   You should see the following:
+   This is Class 1.
+   This is Class 2.

```
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = protocols
protocols_OBJC_FILES = ClassFirst.m
ClassSecond.m main.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

Listing 8.29 GNUmakefile.