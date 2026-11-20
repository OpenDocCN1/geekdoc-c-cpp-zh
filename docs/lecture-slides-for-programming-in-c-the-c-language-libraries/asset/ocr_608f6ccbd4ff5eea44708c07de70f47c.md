A torn write is a write operation that (due to lack of atomicity) has only partially written its value when another (concurrent) read or write operation on the same location is performed.

Consider a two-byte unsigned (big-endian) integer variable x, which is initially 0.

Suppose that the following (nonatomic) memory operations overlap in time:

+   - thread 1 writes 1234 (hexadecimal) to x; and
+   - thread 2 writes 5678 (hexadecimal) to x.

Initially, x is 0:

| Byte 0 | Byte 1 |
|---|---|
| 00 | 00 |

Thread 1 writes 12 to the first byte of x, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 12 | 00 |

Thread 2 writes 56 and 78 to the first and second bytes of x, respectively, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 56 | 78 |

Thread 1 writes 34 to the second byte of x, yielding:

| Byte 0 | Byte 1 |
|---|---|
| 56 | 34 |

The resulting value in x (i.e., 5634) is neither the value written by thread 1 (i.e., 1234) nor the value written by thread 2 (i.e., 5678).