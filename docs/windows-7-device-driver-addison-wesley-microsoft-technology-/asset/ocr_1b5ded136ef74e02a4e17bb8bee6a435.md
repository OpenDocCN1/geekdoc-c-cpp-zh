some additional make directives that handle two targets that aren't covered by makefile.def. The following example shows the contents of Featured Toaster's makefile.inc file:

```
_LNG=$( LANGUAGE)
_INX=.
STAMP=$(STAMPINF_PATH) -F $@ -a $(_BUILDARCH) -v 1.0.0.0
$(OBJ_PATH)\$(0)\$(INF_NAME) .inf: $(_INX)\$(INF_NAME) .inx
copy $(_INX)\$(OBJ) .inx $@
$(STAMP)
mofcomp: $(OBJ_PATH)\$(0)\toaster.bmf
$(OBJ_PATH)\$(0)\toaster.bmf: toaster.mof
mofcomp -mmi -B:$(OBJ_PATH)\$(0)\toaster.bmf toaster.mof
winmofck -n -hs $(OBJ_PATH)\$(0)\ToasterMof.h -
w$(OBJ_PATH)\$(0)\htm $(OBJ_PATH)\$(0)\toaster.bmf
```

The first part of makefile.inc uses the project's INF file, wdffeatured.inx, to produce an architecture-specific INF file. The second part of makefile.inc produces the WMI target file.

# 8.4.2 The Sources File

The Sources file contains most of the project-specific information that the build utility uses to build the project. It consists of a series of directives that assign project-specific values to a set of macros and environment variables. The following example shows the contents of the Featured Toaster Sources file, which is a typical Sources file for a simple KMDF driver.

```
TARGETNAME=wddffeatured
TARGETTYPE=DRIVER
KMDF_VERSION=1.5
INF_NAME=wdffeatured
MISCFILES=$(OBJ_PATH)\$(0)\$(INF_NAME) .inf
INCLUDES = $(INCLUDES) ;..\..\inc;\shared
NTTARGETFILES=
NTTARGETFILE0=mofcomp
#
# List of source files to compile.
```