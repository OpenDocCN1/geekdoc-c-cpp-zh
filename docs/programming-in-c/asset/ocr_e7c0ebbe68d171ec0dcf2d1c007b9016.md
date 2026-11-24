Now i = 6666 in hex will be 1A0A
Let j = i >> 4 ;
The bits will be shifted by 4 places.
Therefore, j = 01A0
i = 015012 in octal
if j = i >>> 3 then
j = 001501

# Left Shift Operator

j = i << p
will shift i by p bits and store it in j.
What happens to the right most bits shifted? Zeros will be inserted whenever a bit is shifted.
i = 015012 /* octal number */
j = i << 3 ;
Their result will be 150120
i = 1A0A ; /* hexadecimal number */
j = i << 4 ;
the shifted number will be
AOAO
Shifting again by 4 bits will give 0A00
Check by shifting the octal number 150120 to the left by 3 bits. The result will be 501200.
Find out the reason yourself.

# And Operator

It compares two bits, and if both are 1, the output is 1, otherwise zero. This can be used to mask some sets of bits. Assuming that we want to check only the 16th bit in the 16-bit word of a number, we can carry out AND of the number and word with the 16th bit 1 and all other 15 bits 0. When you AND it the 15 bits will be 0 and 16th bit will be a 0 or 1, depending on the number.
Remember to use a single &. We know && stands for logical AND.
This will operate on 2 operands.
Let us have a = 015012 octal
b = 177777
c = a & b will provide an output of c = 015012 octal. Verify by converting into bits.
a = 1A0A hexadecimal
b = 0000
c = a & b will produce c = 0000 hexadecimal because b is all zeros.