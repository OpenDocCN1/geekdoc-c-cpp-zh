the Galois field 2^8, also denoted as GF(2^8). The mathematics behind this is beyond the scope of this book. An example matrix is given for 128-bit key in Figure 6.3.

The first result byte is calculated by multiplying four values of the state column against four values of the first row of the matrix. The result of each multiplication is then XORed to produce 1 byte like below:

```
S_{0,0} = (S_{0,0}*2) XOR (S_{1,0}*3) XOR (S_{2,0}*1) XOR (S_{3,0}*1)
```

This procedure is repeated again with each byte of all columns of the state, until there is no more state column. As a result of this multiplication, the four bytes in the first column are replaced by the following:

```
S_{0,0} = (S_{0,0}*2) XOR (S_{1,0}*3) XOR (S_{2,0}*1) XOR (S_{3,0}*1)
S_{1,0} = (S_{0,0}*1) XOR (S_{1,0}*2) XOR (S_{2,0}*3) XOR (S_{3,0}*1)
S_{2,0} = (S_{0,0}*1) XOR (S_{1,0}*1) XOR (S_{2,0}*2) XOR (S_{3,0}*3)
S_{3,0} = (S_{0,0}*3) XOR (S_{1,0}*1) XOR (S_{2,0}*1) XOR (S_{3,0}*2)
```

This multiplication value also could be achieved using a two-table lookup represented in hexadecimal numbers and indexed with a hexadecimal digit. They are called the L-Table and E-Table and are given in Tables 6.5 and 6.6, respectively.

The result of the multiplication could be found from the L lookup table, followed by the addition of the results (+, not a bitwise AND), followed by a lookup to the E-table. The numbers being multiplied are 1 byte each and are represented in

![](bbox=[0.22, 0.71, 0.78, 0.85])

Figure 6.3 128-bit key state and its multiplication matrix.