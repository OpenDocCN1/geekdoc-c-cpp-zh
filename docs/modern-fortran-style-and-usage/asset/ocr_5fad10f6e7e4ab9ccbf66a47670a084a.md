flags that began signaling an exception in the procedure will remain signaling on return.

# 13.4 Bit Manipulation

Fortran provides a set of intrinsic procedures to allow the manipulation of individual bits within data items. Generally, bit manipulation centers around the packing of multiple small fields of data into a larger data item, and the extraction of the fields when needed. This is often needed when interfacing with external data layouts and hardware devices that are not directly supported by the compiler in use. A programmer might even recognize bit-oriented shortcuts to use instead of more time-consuming operations. For example, certain integer division operations can be performed by using simple bit shifts, thereby avoiding the need for using a more expensive general division algorithm in time critical code.

However, by their nature, bit manipulation operations introduce portability and code clarity problems. Therefore, their use should be as isolated and well documented as possible. In particular, named constants should be used wherever possible to identify bit field sizes and positions.

# 175. Use high-level bit manipulation.

The fundamental tools for bit manipulation on integers are the “shifting and masking” intrinsic functions. These include ishft (end-off shift), ishftc (circular shift), iand (logical product), ior (logical sum or inclusive OR), ieor (logical difference or exclusive-OR), and not (bit inversion). By combining these operations in various ways, any bit manipulation may be performed. However, there are additional intrinsic functions that can simplify code. Depending on the hardware in use, some may even directly translate into more efficient machine instruction sequences.

It is important to note that specifying a positive value for the second argument in ishft and ishftc, the shift count, indicates a “left shift.” Likewise, a negative value specifies a “right shift.” With an end-off shift, vacated bit positions are filled with zero bits. With a circular shift, bits are “wrapped around.”

The ibits intrinsic function extracts a field of bits without explicitly coding the shift and mask operation. This is equivalent to shifting to the desired bit field to the right-hand side of the integer, and then extracting the field with an OR operation:

```
! instead of:
my.new-bits = iand (i=ishft (i=my_data , shift =-12), &
j=b'111111')
```

```
! use:
integer , parameter :: FIELD.POS = 12
```