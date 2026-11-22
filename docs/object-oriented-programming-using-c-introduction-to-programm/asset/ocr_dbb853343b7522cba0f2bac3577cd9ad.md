large objects from a Web site. The smaller an object is, the faster you can send it over a network, cable, or telephone lines to another user.

When you declare a field to be a bit field, the field type must be `int` or `unsigned int`. When a field is `type int`, it can hold both positive and negative numbers—the far left bit is reserved to hold the sign and the other seven bits represent the value. When a field is type `unsigned int`, then it must be positive, because no bit is reserved for a sign, and all eight bits are used to store the value. The advantage of using `unsigned int` when storing bit fields is that when no bit is needed for a sign, more data can be stored. You declare a field to be an unsigned `int` in one of two ways—you can use the type name `unsigned int`, or you simply can use `unsigned`, which the compiler interprets as `unsigned int`.

When you declare bit fields, you can assign values to them in the same way you assign values to ordinary non-bit fields. That is, you can use an integer constant or integer variable that holds a 1 or 0 and assign it to a bit field, and C++ takes care of the conversion. Similarly, the comparison operators, such as `==`, `<`, and `>`, work with bits in the same way they work with integers.

When you want to store a 0 or a 1, you can use a single bit. If you want to store larger values, you need more bits. Table 14-2 shows that you need at least two bits of storage to represent the value 2 or 3. Similarly, you need three bits to represent 4, 5, 6, or 7. When you want to store a small value that requires more storage space than a bit, but not as much as a byte or an integer, you simply increase the number following the colon in the declaration of the bit field. For example, `int ifield:2;` declares a field that is two bits in size. Within a two-bit field, you can store four values—00, 01, 10, and 11. If you examine Table 14-2, you can see that these four values are the equivalents of the decimal values 0, 1, 2 and 3.

39 If you assign a value other than 0 or 1 to a bit field that can store only one bit, all bits except the rightmost position, or 1 in the far right position.

35 You cannot use the address operator (&) with a bit field. You can store only addresses of whole bytes or larger objects.

+   # TWO TRUTHS AND A LIE: USING INDIVIDUAL BITS TO STORE DATA
+   
+   1. On most computer systems, the 0 or 1 stored in an `int` requires less storage than the same value stored in a `double`.
+   2. In all computer systems, the 0 or 1 stored in a bit takes far less room than the same value stored in either an integer or a `double`.
+   3. You declare a field to be a single bit by using the data type `bit` before the identifier.

# CONVERTING A GROUP OF BIT FIELDS TO AN INTEGER VALUE

For convenience, you can picture a group of bit fields as a single byte or integer. For example, consider the partial Employee class definition shown in Figure 14-6. Besides an ID number, every `Employee`—contains eight yes-or-no fields that indicate Employee attributes, such as whether the `Employee` is full-time, and whether the `Employee` requires a deduction for medical insurance.