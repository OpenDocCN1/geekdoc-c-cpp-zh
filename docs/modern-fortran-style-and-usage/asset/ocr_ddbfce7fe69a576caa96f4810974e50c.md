In addition, each change to the file via the source code control system allows the insertion of commentary describing the change. The text is maintained for future review.

A version numbering scheme should also be maintained for the program or library as a whole. Typically these version numbers will use digits separated by periods indicating major, minor, and bug-fix levels. A major release is one where the new features are of such significance that a shift in how a user uses the code may occur. A minor release may signify that features with little impact to existing use have been added and that a large number of bugs have been fixed. Sometimes developers release a very small number of changes purely to fix specific bugs that have been discovered since the previous major or minor releases.

A common convention is to allow a user to specify an option on the command line, such as -V or --version, that causes the program to print out its version. Programs might also print their version on one of the output files or on the screen. Note that programs can read arguments from the command line with the get_command_argument intrinsic procedure.

```
$ prog1 --version
prog1 (Elements utilities) 3.1.4 $
```

Additionally, especially in the case of libraries that are used by a number of applications, it is useful to maintain a module variable within the library containing the version string. A module procedure can be written to return the string so that a caller can determine which version of the library is in use. Likewise, the CVS Id can be packed into a character string that can be extracted with tools such as the Unix strings command. By doing this you can ensure that the source file and the object file match.

```
! www Exp $
module Version_mod
implicit none
private
public :: Check_version_option , Get_version
! Because of space requirements, literal constant
! CVS.ID is shown on 2 lines. CVS will write it on
! one line.
character(*), parameter :: CVS.ID = &
' $Id: ProgForAuditability.tex, v 1.16 2010-12-18 &
&23:26:02 clerman Exp $'
character(*), parameter :: VERSION_STRING = '3.1.4'
contains
```