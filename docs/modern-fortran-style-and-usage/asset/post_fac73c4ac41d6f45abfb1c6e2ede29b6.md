
## Input and Output

Reading data and writing results are fundamental operations that are common to almost all programs. Fortran provides a built-in set of input/output (I/O) statements. These statements generally operate on data files residing on disk drives, and with devices, such as keyboards and console displays, which can be presented to a program by the operating system in a file-like manner. Different devices have different capabilities, not all operations are supported on each one. The executable I/O statements, divided into two groups, are shown in Table 8.1.

Fortran has always structured its I/O capabilities around the read and write statements. These statements operate on Fortran "units," which are represented by simple cardinal numbers called "unit numbers." A unit that is connected to a data file typically occupies system resources, such as buffers and file descriptors, from the time it is connected, until the file is closed, until the time it is disconnected using the close statement.

### 8.1 General I/O Operations

### 102. Use the named constants in the intrinsic module iso_fortran.env.

The intrinsic module iso_fortran.env provides named constants to help make applications portable. These named constants include values for standard input, output, and error unit numbers, such as INPUT_UNIT, OUTPUT_UNIT, and various values returned by the iostat specifier, such as IOSTAT_END, an argument common to many of the I/O statements that return an integer indicating the success or the failure of the I/O operation (see Rules 104 and 105).

These named constants should always be used instead of hard coding constants such as the numbers 5 and 6 for units.

```fortran
use iso_fortran.env

read_points: do
   read (INPUT_UNIT, *, iostat=ioerror) x, y, z
   select case (ioerror)
   case (IOSTAT_END)
      exit
   case default
      write (ERROR_UNIT, *) "input error encountered"
```

| Statement | Purpose |
|---|---|
| | Main Statements |
| close | Release a file from a unit number |
| inquire | Obtain information about files and units |
| open | Associate a file to a unit number |
| print | Write formatted data to the default output unit |
| read | Read formatted and unformatted data from a unit |
| write | Write formatted and unformatted data to a unit |
| | Auxiliary Statements |
| backspace | Position a sequential access unit back one record |
| endfile | Write a sequential "end-of-file" record (obsolete) |
| flush | Ensure coherency between any buffering and the unit |
| rewind | Position a sequential access unit to its beginning |
| wait | Wait for an asynchronous I/O operation to complete |

```fortran
stop 1
end select
...
end do read_points
```

### 103. Manage unit numbers as a resource.

All user-defined unit numbers should be centrally managed. A module is a convenient place for this purpose. At a minimum, named constants should be provided for each unit number, such as GRID_UNIT, TEMP_UNIT, and so forth, as shown at the beginning of the following module Lun_mod. Fortran processors typically predefine single digit unit numbers such as 5 and 6, and implementations vary. So the code starts with unit 10 to avoid them:

### Listing 8.1: Module Lun_mod

```fortran
module Lun_mod
  implicit none

  ! Use enumerators to provide unique ordinals.
  enum, bind (C)
    enumerator :: NO_UNIT = -1, &
      GRID_UNIT = 10, TEMP_UNIT, PRESSURE_UNIT, &
      LU_LOWER, LU_UPPER = 99
  end enum

  private
  public :: GRID_UNIT, Get_LUN, PRESSURE_UNIT, TEMP_UNIT

  integer, parameter :: PRESET_ERROR = 1
```

```fortran
contains
subroutine GetLUN (lun, io_stat)
    integer, intent (out) :: lun
    integer, intent (out) :: io_stat

    integer :: i
    logical :: is_open

    ! Preset error condition.
    io_stat = PRESET_ERROR
    lun = NO_UNIT
    do i = LU_LOWER, LU_UPPER
        inquire (unit=i, opened=is_open)
        if (.not. is_open) exit
    end do

    if (i <= LU_UPPER) then
        ! Found an unused unit.
        io_stat = 0
        lun = i
    end if

end subroutine GetLUN
end module Lun_mod
```

In applications where many unit numbers are opened and closed, or in the case of a library routine that might be mixed with any number of applications, it may be better to develop a routine to dole out unit numbers on an as-needed basis. Before an `open` statement, a routine can be called to search a range of unit numbers for one that is currently unused. The `inquire` statement may be used for this purpose. Subroutine `GetLUN` in the previous module performs this task.

This code had two potential problems: The named constants may need to be adjusted for different processors; and the `GetLUN` is not atomic and could fail in a concurrent programming environment such as OpenMP.

To at least partially fix the latter problem, the `GetLUN` procedure would need to remember which unit numbers it has doled out, perhaps via a private array at module scope. A companion `Free_LUN` routine would need to be used to mark the unit number as unused after a `close` statement was used.

To avoid these problems altogether, Fortran 2008 allows an `open` statement to issue a unique unit number and return it for use in later I/O statements such as `read` and `write`. This capability is specified via the `newunit` specifier. The unit number returned has a negative value, so as to not conflict with user-defined unit numbers, which must, by the standard, be nonnegative integers.

```fortran
open (newunit=elev_unit, file='elevation_data.txt', ...)
read (unit=elev_unit, iostat=ierr) elevations
```

### 104. Use the optional iostat= specifier in all input/output statements to verify that the operation was successful and to control the program flow.

Always consider checking the success or failure of input/output (I/O) operations. The statements read, write, open, close, backspace, endfile, rewind, and inquire all accept the optional specifier iostat=. The alternative, letting the program abort on an error, can prevent proper unit testing. It also does not lead to "user-friendly" applications (see Rule 118).

Generally open statements and the first read or write statements on a unit are the most susceptible to file access errors. Read statements are especially vulnerable to bad input files created by other programs. On output, checking iostat= may not be very important on small files. However, when writing voluminous output, the operation can be affected by available disk space or other device restrictions, so it should be checked.

The iso_fortran.env intrinsic module contains two named constants that can be used in conjunction with the iostat= specifier. These are IOSTAT_END, the value returned by iostat when an end-of-file condition is encountered, and IOSTAT_EOR, the value when an end-of-record condition is encountered. (IOSTAT_EOR is used when performing partial record processing with advance="no".) Also, the iomsg= specifier may be used to obtain the error message associated with the iostat= value (see Rule 102).

Here is an example demonstrating the use of these named constants and iomsg= with the read statement when reading from a file that contains an unknown number of records. You can use the value returned by the iostat= specifier to terminate reading (see Rule 80).

```fortran
use iso_fortran.env, only : IOSTAT_END, IOSTAT_EOR

integer, parameter :: READ_UNIT = 10, IOMSG_LEN = 200, &
   NAME_LEN = 50
character (len=IOMSG_LEN) :: io_msg
character (len=NAME_LEN) :: emp_name
integer :: io_stat, emp_id, no_recs
real :: salary

! read and count input records.
no_recs = 0
read_input: do
   read (unit=READ_UNIT, fmt="(i9, a, f10.3)", &
      iostat=io_stat, iomsg=io_msg) emp_id, &
      emp_name, salary
   ! input read: (end-of-record constitutes an error)
   select case (io_stat)
      case (-1, IOSTAT_EOR)
         call Process_err (READ_UNIT, io_stat, io_msg)
      case (IOSTAT_END)
         call Process_end_of_input (no_recs)
      case default
   end select

   ! have a record, so count it and process it.
   no_recs = no_recs + 1
   call Process_name (emp_id, trim(emp_name), salary, &
                      no_recs)
end do read_input
```

### 105. Use open and close statements for all data files.

All data files should have associated open statements to dynamically open the file. The open statement also serves to document the file, its access, and usage. Reconnected unit numbers, with the exception of INPUT_UNIT, OUTPUT_UNIT, and ERROR_UNIT should be avoided for two reasons: They are not self-documenting, and implementation varies considerably between Fortran environments. Although the only required specifier in an open statement is unit for the unit number, more specifiers should be used for their documentation value. Especially recommended for all files are the following specifiers:

- file (the file name)
- access ("sequential", "direct", "stream")
- status ("new", "old", "unknown", "replace", "scratch")
- action ("read", "write", "readwrite")
- iostat (to handle errors)
- iomsg (to provide error message text)

The status and action specifiers allow the runtime library to check for the expected state of the file as early as possible.

Here is code that demonstrates opening and reading from a file. It uses the iomsg and the Fortran 2008 newunit specifiers as well as some of the familiar ones previously described.

### Listing 8.2: Subroutine Process_elev_file

```fortran
subroutine Process_elev_file ()
   use iso_fortran.env, only : ERROR_UNIT
   integer, parameter :: IOMSG_LEN = 200
   character (*), parameter :: ELEV_FILE = 'elev_data.txt'
   character (len=IOMSG_LEN) :: iotext
   integer :: ioerr, elev_unit

   open (newunit=elev_unit, file=ELEV_FILE, &
```
