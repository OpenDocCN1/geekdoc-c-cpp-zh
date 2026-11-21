

```
status='old', action='read' , iostat=ioerr , &
iomsg=io_txt)
if (ioerr /= 0) then
write (ERROR_UNIT, *) 'problem opening: ' , &
ELEV_FILE, 'for reading.'
write (ERROR_UNIT, *) 'message : ' , &
trim (io_txt)
stop ! Or return an error to the caller.
end if
do
read (elev_unit , *, iostat=ioerr, iomsg=io_txt) &
height , temperature , pressure
if (ioerr /= 0) exit
end do
if (ioerr /= IOSTAT_END) then
write (ERROR_UNIT, *) 'problem reading: ', ELEV_FILE
write (ERROR_UNIT, *) 'message : ' , &
trim (io_txt)
stop 2 ! Or return an error to the caller.
end if
end subroutine Process_elev_file
```

## 106. 使用 inquire 语句计算直接访问记录长度。

直接访问文件具有固定长度的记录。记录大小必须在 open 语句中使用 recl 说明符指定。recl 说明符中使用的单位称为文件存储单元或 FSU。FSU 的度量方式由实现定义。通常它要么是字符的大小（例如，8 位字节），要么是数值存储单元 NSU 的大小（例如，许多现代计算机上通常为 32 位）。当 I/O 列表由不同数据类型组成，每种类型都有特定的对齐要求时，也常难以可靠地计算总记录大小。编译器对机器和环境特定的填充要求也会有所不同。

为了以可移植的方式计算记录的大小，应使用 inquire 语句。在这种模式下，inquire 语句的写法很像文件的 read 或 write 语句，因为它有一个 I/O 列表。给定 I/O 列表的记录长度通过 recl 值返回。

```
character (len=DESCRIPTION_LEN) :: fil_txt
real :: x_pos, y_pos, z_pos
integer :: point_recl, i_rec, ioerr, point_unit
character (len=IOMSG_LEN) :: msg_txt
...
inquire (recl=point_recl) fil_txt, x_pos, y_pos, z_pos
open (unit=point_unit , file='points_file' , &
access='direct' , recl=point_recl , status='old' , &
action='read' , iostat=ioerr , iomsg=msg_txt)
...
read ( point_unit , rec=i_rec , iostat=ioerr , &
iomsg=msg_txt) fil_txt , x_pos , y_pos , z_pos
```

## 107. 读写数组时，仅在需要更改默认存储顺序时才使用隐含循环。

读写整个数组时，在 I/O 列表中应使用数组名，而非隐含 do 循环。隐含 do 循环可能难以阅读。此外，有些编译器已知会按元素逐个调用其内部 I/O 库，这可能在大文件上导致隐藏的性能问题。只需简单地写出数组名，代码就清晰且执行迅速。以下有两个示例：一个展示完整矩阵，第二个展示数组节（参见规则 31）：

```
integer :: my_data(:,:)
integer :: io_err
character (len=IOMSG_LEN) :: msg_txt
...
write (unit=data_unit, iostat=io_err , &
iomsg=msg_txt) my_data
```

```
integer :: my_data(:,:)
integer :: i1 , i2 , j1 , j2
...
write ( unit=data_unit ) my_data(i1:i2 , j1:j2)
```

隐含 do 应保留用于不需要正常 Fortran 列优先存储顺序的情况。以下代码构建运行时格式，然后按行写出矩阵：

```
real :: result_table(:,:)
character(FRMT_LEN) :: fmt
integer :: i , j
! Print the table in human readable form.
write (fmt , '(a , i0 , a)' ) '(' , &
ubound (result_table , dim=2) , 'f8.4')'
do i = 1 , ubound (result_table , dim=1)
write (*, fmt) (result_table(i , j) , &
j=1 , ubound (result_table , dim=2) )
end do
```

## 108. 写入和读回数据文件时使用相同的格式和 I/O 列表。

程序将中间数据写入文件，然后在稍后读回结果，这是常见的情况。读取程序可以是写入文件的同一程序，也可能是由不同作者编写的不同程序。

write 语句中的 I/O 列表应与相应的 read 语句中的 I/O 列表相同。这确保写出的数据项和记录长度与读回数据时预期的一致。例如：

```
write (temp_unit, iostat=io_error) i, j, k, r, s, t
...
read (temp_unit, iostat=io_error) i, j, k, r, s, t
```

有时 I/O 列表会有细微差别，但仍可以尽可能地排列得肉眼相近。此示例在写出数组本身之前先写出数组的大小。读取程序预期先读取数组的大小，为它们分配空间，然后再读取数组。

```
write (temp_unit, iostat=io_error) size (arr1) &
write (temp_unit, iostat=io_error) arr1, arr2
...
rewind (temp_unit, iostat=io_error)
read (temp_unit, iostat=io_error) arr1_len, arr2_len
allocate (arr1 (arr1_len), stat=alloc_error)
allocate (arr2 (arr2_len), stat=alloc_error)
read (temp_unit, iostat=io_error) arr1, arr2
```

使用格式化 I/O 时，命名字符常量和一般字符串可以作为传统格式语句的替代方案。这些方法的优点在于它们可以位于模块作用域，以便在过程之间使用通用定义。当写为命名常量时，编译器通常会像检查格式语句一样彻底地检查格式中的错误。

## 109. 每个数据传输语句只读写单个数据记录。

在格式化 I/O 中，如果在一个 write 语句中执行多个操作，格式规范可能会变得相当复杂。建议每个数据传输语句只写入或读取单个记录，以使代码更易于理解。在读取时，如果需要跳过记录，可以作例外。发生这种情况时，应插入注释说明正在跳过的内容，如下所示（"Cmnt-1"）：

```
write (rep_unit, *, iostat=io_err) 'Output table:'
write (rep_unit, *, iostat=io_err) &
'index description values'
write (rep_unit, *, iostat=io_err) &
do i = 1, ubound (objects)
write (rep_unit, fmt='(i0, a, f10.4)', &
iostat=io_err) i, objects(i)%description , &
objects(i)%num_value
end do
...
rewind (rep_unit, iostat=io_err)
! *Cmnt-1: comment skipping
read (rep_unit, *, iostat=io_err) ! skip title
read (rep_unit, *, iostat=io_err) ! skip col. title
read (rep_unit, *, iostat=io_err) ! skip hyphens
do i = 1, ubound (objects)
read (rep_unit, '(i0, a, f10.4)', iostat=io_err) &
i, objects(i)%description , objects(i)%num_value
if (io_err /= 0) exit
end do
```

## 110. 为每个派生类型编写 I/O 例程时，考虑使用定义的派生类型 I/O。

派生类型通常与处理该类型基本操作的过程一起封装在模块中。所有派生类型都应为该类型的对象提供 I/O 例程，至少包括一个用于打印调试信息的例程（参见规则 133）。也可以实现用于写入文件和从输入文件读取的例程。在 Fortran 2003 之前，一组有限的默认规则管辖派生类型的 I/O。从 Fortran 2003 开始，可以使用派生类型 I/O（DTIO）设施，通过指定用户提供的例程来执行类型的 I/O，从而覆盖默认规则。用户提供的 DTIO 例程在类型声明的类型绑定过程部分中指定。它们有一个由 Fortran 标准定义的特定虚拟参数列表。在格式化 I/O 中，DTIO 设施通过在 read 和 write 语句的格式中使用 "DT" 编辑描述符来调用。列表定向和名单列表形式的格式化 I/O 也受支持（参见规则 112）。以下是一个示例：

### 列表 8.3: 程序 DTIO_demo

```
module My_type_mod
implicit none
private
type, public :: my_type_t
integer :: i, j, k
real :: r, s, t

contains
procedure :: Debug_print
generic :: Print => Debug_print

! DTIO routine
generic :: write (formatted) => Debug_print
end type my_type_t
contains

subroutine Debug_print (this, unit, iotype, v_list, &
iostat, iomsg)
use iso_fortran_env, only : ERROR_UNIT
class(my_type_t), intent(in) :: this
integer, intent(in) :: unit

! iotype is either 'DT' with a user-supplied suffix ,
! 'NAMELIST', or 'LISTDIRECTED'.
! v_list(1...) v_list(6) contain field widths for
! each of the six derived type components,
! Not used in this example.

character(len=*), intent (in) :: iotype
integer, intent (in) :: v_list(:)
integer, intent (out) :: iostat
character(len=*), intent (in out) :: iomsg
integer :: i_pass

iostat = 0
iomsg = ""
! single-pass loop provides exit point.
!(F2008 Alternative: this_block: block)
this_block: do i_pass = 1, 1
write (unit, *, iostat=iostat, iomsg=iomsg) &
my_type_t:
if (iostat /= 0) exit this_block
if ((iotype(1:2) == 'DT' .and. len(iotype) > 2) &
write (unit, *, iostat=iostat, iomsg=iomsg) &
iotype(3:)
if (iotype(3:)
write (unit, *, iostat=iostat, iomsg=iomsg) &
components i, j, k: '%', this%i, &
if (iostat /= 0) exit this_block
write (unit, *, iostat=iostat, iomsg=iomsg) &
r, s, t: '%', this%r, this%s, this%t
end !(F2008 Alternative: end block this_block)
end do this_block
```

