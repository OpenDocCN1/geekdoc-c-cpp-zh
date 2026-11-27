number of bits provided by a variable's data type, overflow or underflow occurs.

Just as a bucket will overflow if you try to put more water in it than it can hold, a variable will overflow if you attempt to store a value in it that is too big to store. It has available. Let's look at an example. Suppose a short int that uses 2 bytes of memory has the following value stored in it.

![](bbox=[0.1, 0.25, 0.9, 0.3])

This is the binary representation of 32,767, the largest value that will fit in this data type. Without going into the details of how negative numbers are stored, it is helpful to understand that for integer data types that store both positive and negative numbers, a number with a 0 in the high order bit (i.e., leftmost) bit is interpreted as a positive number and a number with a 1 in the high order bit is interpreted as a negative number. If we add 1 to the value stored in the short int variable, the variable will now be holding the following bit pattern.

![](bbox=[0.1, 0.55, 0.9, 0.6])

But this is not 32,768. It is interpreted as a negative number instead, which was not what was intended. A binary 1 has "flowed" into the high bit position. This is called overflow.

Likewise, when an integer variable is holding the value at the far end of its data type's negative range and it is subtracted from it, the 1 in its high order bit will become a 0 and the resulting number will be interpreted as a positive number. This is another example of overflow.

In addition to overflow, floating-point values can also experience underflow. This occurs when a