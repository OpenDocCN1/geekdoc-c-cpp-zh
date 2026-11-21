

read (AIO_UNIT, asynchronous='yes', id=id1, &
     iomsg=iomsg11, iostat=ios11) buf1

IO_loop: do
   ! Issue read on buffer 2, then compute with
   ! buffer 1.
   read_number = read_number + 1
   print *, 'issuing read no.', read_number
   read (AIO_UNIT, asynchronous='yes', id=id2, &
        iomsg=iomsg21, iostat=ios21) buf2

   iomsg11 = ''
   inquire (AIO_UNIT, id=id1, pending=pending1, &
        iomsg=iomsg11)
   if (.not. pending1 .and. ios11 == IOSTAT_END) then
      print *, 'inquiry 1 msg = ', trim (iomsg11)
      buf.compute => null ()
      exit IO_loop
   end if

   iomsg12 = ''
   wait (AIO_UNIT, id=id1, iomsg=iomsg12, iostat=ios12)
   if (ios12 == IOSTAT_END) then
      print *, 'waiting 1 msg = ', trim (iomsg12)
      buf.compute => buf2
      exit IO_loop
   end if

   buf.compute => buf1
   call compute (buf.compute)

   ! Issue read on buffer 1, then compute with
   ! buffer 2.
   read_number = read_number + 1
   print *, 'issuing read no.', read_number
   read (AIO_UNIT, asynchronous='yes', id=id1, &
        iomsg=iomsg11, iostat=ios11) buf1

   inquire (AIO_UNIT, id=id2, pending=pending2, &
        iomsg=iomsg21)
   if (.not. pending2 .and. ios21 == IOSTAT_END) then
      print *, 'inquiry 2 msg = ', trim (iomsg21)
      buf.compute => null ()
      exit IO_loop
   end if
iomsg22 = ""
wait (AIO_UNIT, id=id2, iomsg=iomsg22, iostat=ios22)
if (ios22 == IOSTAT_END) then
    print *, 'waiting 2 msg = ', trim (iomsg22)
    buf.compute => buf1
    exit IO_loop
end if

buf.compute => buf2
call compute (buf.compute)
end do IO_loop

! Final compute portion.
if (associated (buf.compute)) &
    call compute (buf.compute)

iomsg11 = ""
close (AIO_UNIT, iostat=io_err, iomsg=iomsg11)
if (io_err /= 0) &
    print *, 'problem closing ' // trim (iomsg11)
end program Dubf_example

A limitation in the Fortran implementation of asynchronous I/O is that there is no way to program a “time-out” or otherwise cancel the request once a request is issued.

## 8.2 Formatted, Unformatted, and Stream I/O

### 112. Use formatted I/O for human-readable files.

Formatted I/O involves the reading and writing of files containing text and character data that can be read and are understandable in a context in which they are used in the program. They can be created with a text editor, viewed and manipulated with various operating system tools such as a sort utility, and printed on printers.

In all formatted I/O transfers, when numeric variables are read and written, a conversion process must be performed. There are two steps to the process: First, the specified format must be interpreted in order to define how each I/O list item will be converted. The second step is to process each I/O list item according to the desired conversion. These steps require work by the central processor, and so may be time-consuming when used with large data files.

Because of the conversion process, floating-point data can suffer loss of precision when used with formatted I/O. For example, a 64-bit IEEE floating-point variable can represent about 17 decimal digits. If the formats specify fewer digits on an output file, accuracy could be lost when the file is read back in.

For such data, when storing intermediate results for future reuse, it may be better to use unformatted I/O (see Rule 117).

Formatted I/O comes in several forms: The most common is specified by a format string or format statement in conjunction with the fmt specifier in read or write statements (see Rules 113 and 114).

```
read (point_data_unit, fmt='(3I0)') i, j, k
...
write (output_unit, fmt=100) x, y, z
100 format (' The answers are: ', f38.3)
```

A second form, called “list-directed” I/O, is specified by using an asterisk with the fmt specifier. List-directed I/O uses Fortran-defined rules for performing a reasonable, but not always desirable set of conversions. This is especially the case with floating-point variable output. The full conversion of each numeric item may involve dozens of digits, quickly leading to output that is difficult to read.

```
write (unit=*, fmt=*) 'x, y, z = ', x, y, z
```

A third form is called “namelist” I/O. As with list-directed I/O, namelist I/O uses a predefined set of rules for performing conversions. It also moves the I/O list away from the individual read and write statements, and into special namelist statements that define namelist group names. These namelist group names are then used as needed. If derived types are to be printed with namelist, consider using the sequence statement in the derived-type definition so the namelist output will not be rearranged (see Rule 110).

```
namelist /elev/ height, temperature, pressure
...
read (ELEV_UNIT, nml=elev, iostat=ioerr, iomsg=msgtxt)
```

Data records within a namelist file contain the namelist group name, the individual variable names and their values in name=value form. Each record is terminated with a slash character. Because of the name=value form, on input, the variable names may be in any order. A value may even be omitted, which leaves the original value of the variable unchanged.

```
&elev height=500,
temperature=65.79 !pressure is unchanged
/
&elev height=1000, pressure=12.4, temperature=60.5
/
```

### 113. Use named character constants for frequently used format specifications.

If a format specification is used in I/O statements throughout a module, create a named character constant whose scope is the entire module, and if the specification is used throughout your program, consider placing it in a separate module (see Rules 47, 48, 108, and 114). Traditional format statements are not allowed at module scope. So, for example, you could use the following named character constant:

```
character(*), parameter :: &
NOD-REC-FMT = "a , i0 , a , g14.7 , a")
```

...

```
write (unit = *, fmt=NOD-REC-FMT) &
"Node " , node.id , " Temp: " , node.temp , " deg."
```

### 114. For infrequently used format specifications, use character literals directly in I/O statements.

If a particular format specification is used in only a few locations, the clearest manner to specify it is to embed a character literal in the I/O statement that employs it. In this example, the frequency, response, and phase shift of a transfer function is printed in tabular form (see Rule 113).

```
write (unit=WRITE-UNIT, &
fmt="(t2 , f12.5 , t20 , g14.4 , t40 , g14.7)") &
freq , response , shift
```

### 115. Use internal read and write statement for converting between character strings and numeric items.

A very common requirement when building or interpreting character strings is to convert between decimal digits and their numeric equivalents. Since the formatted I/O statements must perform this task for file I/O, the same statements and conversion capabilities are also available for character strings. The syntax is identical except that the unit number is replaced by a character string (see Rule 199).

```
integer, parameter :: STRING_LEN = 32
character(STRING_LEN) :: string
real :: temperature
...
read (string, fmt='(f8.3)') temperature
```

This example reads character string records from a data file. Based on the first few characters of each record, different conversions are made depending on record type:

### Listing 8.5: Program Read_sensor_file

```
module Pres_mod
implicit none
private
public :: Pressure_process
contains
subroutine Pressure_process(pres, time_stamp)

real, intent(in out) :: pres
character(*), intent(in) :: time_stamp

print *, "Pressure process " // trim(time_stamp)
end subroutine Pressure_process

end module Pres_mod
```

```
module Temp_mod
implicit none
private
public :: Temperature_process

contains

subroutine Temperature_process(temp, time_stamp)
integer, intent(in out) :: temp
character(*), intent(in) :: time_stamp

print *, "Temperature process " // trim(time_stamp)
end subroutine Temperature_process

end module Temp_mod
```

```
program Read_sensor_file
use iso_fortran_env, only : ERROR_UNIT
use Pres_mod, only: Pressure_process
use Temp_mod, only: Temperature_process
implicit none

integer, parameter :: RECORD_LEN = 128, &
MSG_LEN = 200, TIMESTAMP_LEN = 8, &
SEN_UNIT = 10
character(*), parameter ::
SENSOR_FILE='sensor.data.txt'

character(MSG_LEN) :: io_msg
character(RECORD_LEN) :: record
character(TIMESTAMP_LEN) :: timestamp
real :: pressure
integer :: temperature, ioerr, idx_pressure, &
idx_temp

open(unit=SEN_UNIT, file=SENSOR_FILE, &
status='old', action='read', &
iomsg=io_msg, iostat=ioerr)
open_ok: if (ioerr == 0) then
read_record: do
read (SEN_UNIT, fmt='(a)', &
iostat=ioerr, iomsg=io_msg) record
```

