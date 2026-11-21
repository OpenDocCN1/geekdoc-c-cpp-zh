```
status='old', action='read' , iostat=ioerr , &
iomsg=ioxtxt)
if (ioerr /= 0) then
write (ERROR.UNIT, *) 'problem opening: ' , &
ELEV.FILE, 'for reading.'
write (ERROR.UNIT, *) 'message : ' , &
trim (ioxtxt)
stop ! / Or return an error to the caller.
end if
do
read (elev.unit , *, iostat=ioerr, iomsg=ioxtxt) &
height , temperature , pressure
if (ioerr /= 0) exit
end do
if (ioerr /= IOSTAT.END) then
write (ERROR.UNIT, *) 'problem reading: ', ELEV.FILE
write (ERROR.UNIT, *) 'message : ' , &
trim (ioxtxt)
stop 2 ! Or return an error to the caller.
end if
end subroutine Process_elev_file
```

# 106. Use the inquire statement for computing direct-access record length.

Direct access files have fixed-length records. The record size must be specified in the open statement with the recl specifier. The units used in the recl specifier are called file storage units or FSU. It is implementation defined as to how a FSU is measured. Generally it is either the size of a character (e.g., 8-bit bytes), or in numeric storage unit, NSU, size (e.g., often 32-bits for many modern computers). It is also often difficult to reliably calculate the total record size when the I/O list is composed of different data types, each with specific alignment requirements. Compilers will also vary as to padding requirements specific to the machine and environment.

To be able to compute the size of the record in a portable manner, the inquire statement should be used. In this mode, the inquire statement is written very much like a read or write statement for the file, because it has an I/O list. The record length for the given I/O list is returned via the recl value.

```
character (len=DESCRIPTION(LEN) :: fil_txt
real :: x_pos, y_pos, z_pos
integer :: point.recl, i_rec, ioerr, point_unit
character (len=IOMSG.LEN) :: msgstxt
...
inquire (recl=point.recl) fil_txt, x_pos, y_pos, z_pos
open (unit=point_unit , file='points_file' , &
```