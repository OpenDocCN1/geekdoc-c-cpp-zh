
flags that began signaling an exception in the procedure will remain signaling on return.

## 13.4 Bit Manipulation

Fortran provides a set of intrinsic procedures to allow the manipulation of individual bits within data items. Generally, bit manipulation centers around the packing of multiple small fields of data into a larger data item, and the extraction of the fields when needed. This is often needed when interfacing with external data layouts and hardware devices that are not directly supported by the compiler in use. A programmer might even recognize bit-oriented shortcuts to use instead of more time-consuming operations. For example, certain integer division operations can be performed by using simple bit shifts, thereby avoiding the need for using a more expensive general division algorithm in time critical code.

However, by their nature, bit manipulation operations introduce portability and code clarity problems. Therefore, their use should be as isolated and well documented as possible. In particular, named constants should be used wherever possible to identify bit field sizes and positions.

### 175. Use high-level bit manipulation.

The fundamental tools for bit manipulation on integers are the “shifting and masking” intrinsic functions. These include ishft (end-off shift), ishftc (circular shift), iand (logical product), ior (logical sum or inclusive OR), ieor (logical difference or exclusive-OR), and not (bit inversion). By combining these operations in various ways, any bit manipulation may be performed. However, there are additional intrinsic functions that can simplify code. Depending on the hardware in use, some may even directly translate into more efficient machine instruction sequences.

It is important to note that specifying a positive value for the second argument in ishft and ishftc, the shift count, indicates a “left shift.” Likewise, a negative value specifies a “right shift.” With an end-off shift, vacated bit positions are filled with zero bits. With a circular shift, bits are “wrapped around.”

The ibits intrinsic function extracts a field of bits without explicitly coding the shift and mask operation. This is equivalent to shifting to the desired bit field to the right-hand side of the integer, and then extracting the field with an OR operation:

```
! instead of:
my_new_bits = iand (i=ishft (i=my_data , shift =-12), &
j=b'111111')
```

```
! use:
integer , parameter :: FIELD_POS = 12
integer , parameter :: FIELD_WIDTH = 6
...
my_new_bits = ibits (i=my_data , pos=FIELD_POS , &
                     len=FIELD_WIDTH)
```

The mvbits intrinsic subroutine allows insertion of bits into a bit field without explicitly coding multiple shift and mask operations.

```
! instead of:
integer , parameter :: MY_FIELD_MASK = b'111111'
...
! Eliminate unwanted bits
temp1 = iand (i=my_new_bits , j=MY_FIELD_MASK)
! Rotate zeros to low order bits
temp2 = ishftc (i=my_data , shift=-12)
! Eliminate unwanted bits
temp2 = iand (i=temp2 , j=not (MY_FIELD_MASK))
! Insert field and rotate back to correct position
my_data = ishftc (i=ior (i=temp2 , j=temp1) , shift=12)
```

```
! use:
integer , parameter :: FIELD_POS = 12
integer , parameter :: FIELD_WIDTH = 6
...
call mvbits (from=my_new_bits , frompos=0 , &
             length=FIELD_WIDTH , to=my_data , topos=FIELD_POS)
```

Likewise, the ibset, ibclr, and ibtest intrinsic functions allow setting, clearing, and testing of individual bits without explicitly coding multiple shift and mask operations.

### 176. Avoid unwanted data conversion problems.

The bit intrinsic functions in Fortran 2003 operate on normal signed integer variables. When widening from one integer kind to a different kind via simple integer assignment, the sign bit can become a problem. When widening to a larger kind, the sign bit will be “extended” to maintain the representation of the number. Likewise, when narrowing to a smaller kind, the sign will also be maintained, thereby eliminating a possibly desired bit. One solution is to use the transfer intrinsic. Another is to use mvbits.

```
! instead of:
integer(kind=selected_int_kind (8)) :: bits32
integer(kind=selected_int_kind (14)) :: result64
...
! Possibly bad due to sign extension
result64 = bits32
```

```
! use:
result64 = transfer (bits32 , mold=result64)
! or use:
result64 = 0
call mvbits (from=bits32, frompos=0, &
             length=32, to=result64, topos=0)
```

Problems can also occur when attempting to compare bit fields. Since the usual comparison operators assume signed integers, bit fields that include the sign bit may be incorrectly compared. The exclusive-OR intrinsic, ieor, is often used to compare fields. It is especially useful when the bit pattern for –0 is confused with the bit pattern for +0. The Fortran standard requires that comparison be performed as if +0 and –0 are equivalent.

```
! instead of:
integer(kind=selected_int_kind (8)) :: bits_a , bits_b
bits_a = 0
bits_b = z'80000000'
...
! Possibly bad due to sign extension
if (bits_a /= bits_b) then ...
! use:
logical :: is_same
...
do i=bit_size (bits_a)-1, 0, -1
   if (btest (bits_a, i) .neqv. btest (bits_b , i)) exit
   end do
if (i < bit_size (bits_a)) then ...
```

With Fortran 2008, the above loop may then be replaced with the ieor intrinsic function, and then you can use the new popcnt intrinsic function to detect differences.

```
! in F2008, use:
if (popcnt (ieor (bits_a , bits_b)) /= 0) then
```

Worse problems occur when converting between integer and real data types. During conversion, the bits are rearranged and sometimes eliminated. Again, the transfer intrinsic must be used to properly copy the bits without reinterpretation.

```
! instead of:
real(selected_real_kind (6)) :: real_value
integer(selected_int_kind (8)) :: bits
...
! Bad due to data conversion
bits = real_value
```

```
! use:
bits = transfer (real_value , mold=bits)
```

As a further aid to avoid these problems, Fortran 2008 has many additional versions of the intrinsic functions. They still only accept integers, so transfer is still needed to perform bitwise moves between the various data types.

## C Interoperability

### 177. Use Fortran's C interoperability capabilities to interact with C programs.

Due to the enormous popularity of the C programming language (References [46], [38], and [28]), many Fortran programmers need to be able call routines written in C, or written to conform to C calling conventions. Likewise, it is often useful for C programmers to call routines written in Fortran. Beginning with Fortran 2003, there is a new and standard mechanism to allow easier and more portable interfacing between Fortran and C.

Here are some of the topics that must be considered when code written in Fortran accesses that written in C and vice versa:

- The mapping of built-in data types between Fortran and C.
- The mapping of pointers.
- The mapping between Fortran derived types and C structs.
- The mapping of global variables.
- The internal calling sequence mechanisms for passing actual arguments and function return values during procedure calls.
- The mapping of external names between Fortran and C and invocation of functions and procedures.

The next sections present details of these various points. The first deals with the mapping of the basic data types. Using these types, the second section presents the calling mechanism between the two, including mapping of external names; we present a short example. The sections that follow continue presenting the mapping of other types of entities, pointers, global data, and so on, also with short examples.

Two entities are key to C interoperability: the intrinsic module iso_c_binding , and the bind attribute. The first contains named constants, derived types, and module procedures that must be used; the bind attribute allows variables to inter-operate with C.

#### Mapping Intrinsic and Basic Data Types

Each of the named constants defined in module iso_c_binding specifies a kind value that corresponds to a particular basic type in C. Here are two examples:

```
use iso_c_binding , only : C_FLOAT, C_INT
...
integer (kind=C_INT) :: fort_int_value
```
