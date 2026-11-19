
This leads to several other points. Firstly, we could also operate on all of the values in ls2 by operating on ls2 alone. This property of ls2 is called “listability,” and it is a very important attribute of such objects in Mathematica. So for instance we could divide each value we just found by dividing ls2 by 10^100.

```
N[ls2/10^100]
```

{1. x 10^-100, 4. x 10^-100, 2.7 x 10^-99,
2.56 x 10^-98, 3.125 x 10^-97, 4.6656 x 10^-96,
8.23543 x 10^-95, 1.67772 x 10^-93, 3.8742 x 10^-92,
1. x 10^-90, 2.85312 x 10^-89, 8.9161 x 10^-88,
3.02875 x 10^-86, 1.1112 x 10^-84, 4.37894 x 10^-83,
1.84467 x 10^-81, 8.2724 x 10^-80, 3.93464 x 10^-78,
1.97842 x 10^-76, 1.04858 x 10^-74, 5.84259 x 10^-73,
3.41428 x 10^-71, 2.08805 x 10^-69, 1.33374 x 10^-67,
8.88178 x 10^-66, 6.15612 x 10^-64, 4.43426 x 10^-62,
3.31455 x 10^-60, 2.56769 x 10^-58, 2.05891 x 10^-56,
1.70692 x 10^-54, 1.4615 x 10^-52, 1.2911 x 10^-50,
1.17566 x 10^-48, 1.10251 x 10^-46, 1.06387 x 10^-44,
1.05551 x 10^-42, 1.07591 x 10^-40, 1.12595 x 10^-38,
1.20893 x 10^-36, 1.33088 x 10^-34, 1.50131 x 10^-32,
1.73438 x 10^-30, 2.05077 x 10^-28, 2.48064 x 10^-26,
3.06803 x 10^-24, 3.87792 x 10^-22, 5.00702 x 10^-20,
6.60097 x 10^-18, 8.88178 x 10^-16, 1.21921 x 10^-13,
1.70677 x 10^-11, 2.43568 x 10^-9, 3.54212 x 10^-7,
0.0000524745, 0.00791643, 1.21581, 190.031,
30218.2, 4.88737 x 10^6, 8.03748 x 10^8,
1.34365 x 10^11, 2.28273 x 10^13, 3.9402 x 10^15,
6.90825 x 10^17, 1.22998 x 10^20, 2.22337 x 10^22,
4.07949 x 10^24, 7.59604 x 10^26, 1.43504 x 10^29,
2.75006 x 10^31, 5.3449 x 10^33, 1.05334 x 10^36,
2.10449 x 10^38, 4.26182 x 10^40, 8.74647 x 10^42,
1.8188 x 10^45, 3.83159 x 10^47, 8.17599 x 10^49,
1.76685 x 10^52, 3.86622 x 10^54, 8.56517 x 10^56,
1.9208 x 10^59, 4.35973 x 10^61, 1.0014 x 10^64,
2.32738 x 10^66, 5.47236 x 10^68, 1.30159 x 10^71,
3.1312 x 10^73, 7.61773 x 10^75, 1.87399 x 10^78,
4.66101 x 10^80, 1.17196 x 10^83, 2.97864 x 10^85,
7.65143 x 10^87, 1.98627 x 10^90, 5.21025 x 10^92, 1.38088 x 10^95, 3.6973 x 10^97, 1. x 10^100}

Secondly, we also note that the output from this last computation is in scientific notation, whereas ls2 was not; it was written in standard form. It is worth noting that we could have had ls2 in scientific notation, simply by changing the command as follows:

```
ls3 = Table[x^x, {x, 1., 100}]
```

(* By changing the first value of x from the integer 1 to the rational 1., the output switches to scientific notation. *)

{1., 4., 27., 256., 3125., 46656., 823543., 1.67772 x 10^7, 3.8742 x 10^8, 1. x 10^10, 2.85312 x 10^11, 8.9161 x 10^12, 3.02875 x 10^14, 1.1112 x 10^16, 4.37894 x 10^17, 1.84467 x 10^19, 8.2724 x 10^20, 3.93464 x 10^22, 1.97842 x 10^24, 1.04858 x 10^26, 5.84259 x 10^27, 3.41428 x 10^29, 2.08805 x 10^31, 1.33374 x 10^33, 8.88178 x 10^34, 6.15612 x 10^36, 4.43426 x 10^38, 3.31455 x 10^40, 2.56769 x 10^42, 2.05891 x 10^44, 1.70692 x 10^46, 1.4615 x 10^48, 1.2911 x 10^50, 1.17566 x 10^52, 1.10251 x 10^54, 1.06387 x 10^56, 1.05551 x 10^58, 1.07591 x 10^60, 1.12595 x 10^62, 1.20893 x 10^64, 1.33088 x 10^66, 1.50131 x 10^68, 1.73438 x 10^70, 2.05077 x 10^72, 2.48064 x 10^74, 3.06803 x 10^76, 3.87792 x 10^78, 5.00702 x 10^80, 6.60097 x 10^82, 8.88178 x 10^84, 1.21921 x 10^87, 1.70677 x 10^89, 2.43568 x 10^91, 3.54212 x 10^93, 5.24745 x 10^95, 7.91643 x 10^97, 1.21581 x 10^100, 1.90031 x 10^102, 3.02182 x 10^104, 4.88737 x 10^106, 8.03748 x 10^108, 1.34365 x 10^111, 2.28273 x 10^113, 3.9402 x 10^115, 6.90825 x 10^117, 1.22998 x 10^120, 2.22337 x 10^122, 4.07949 x 10^124, 7.59604 x 10^126, 1.43504 x 10^129, 2.75006 x 10^131, 5.3449 x 10^133, 1.05334 x 10^136, 2.10449 x 10^138, 4.26182 x 10^140, 8.74647 x 10^142, 1.8188 x 10^145, 3.83159 x 10^147, 8.17599 x 10^149, 1.76685 x 10^152, 3.86622 x 10^154, 8.56517 x 10^156, 1.9208 x 10^159, 4.35973 x 10^161, 1.0014 x 10^164,
2.32738 x 10^166, 5.47236 x 10^168, 1.30159 x 10^171, 3.1312 x 10^173, 7.61773 x 10^175, 1.87399 x 10^178, 4.66101 x 10^180, 1.17196 x 10^183, 2.97864 x 10^185, 7.65143 x 10^187, 1.98627 x 10^190, 5.21025 x 10^192, 1.38088 x 10^195, 3.6973 x 10^197, 1. x 10^200}

In fact by changing any of the x-range values to rational, the first value of x, the last value of x, or the increment of x from 1 (exact integer value) to 1. (the exact rational value), the output will go over from integers to rational numbers, and Mathematica uses scientific notation because of their size.

We can finish this section with a small bit of matrix algebra and the concept of nesting a Table function inside another Table Function. Firstly, we create a list of dyadic pairs, a list of lists:

```
a1 = Table[{x, y}, {x, 0, 2}, {y, 0, 2}]
```

(* This creates a list of lists *)

{{{0, 0}, {0, 1}, {0, 2}}, {{1, 0}, {1, 1}, {1, 2}}, {{2, 0}, {2, 1}, {2, 2}}}

In linear algebra, this would be displayed as a matrix, so we can output this in MatrixForm:

```
MatrixForm[a1] (* Lists of lists can be put into matrix form *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_39_0.png)

We can transpose the elements, which means that the x and y values of each pair are exchanged. So in the case of {0, 1} its transpose is {1, 0}. Because this is a list, Transpose will do this exchange on all the elements:

```
b1 = Transpose[a1]
```

(* Then list of lists can be transposed *)

{{{0, 0}, {1, 0}, {2, 0}}, {{0, 1}, {1, 1}, {2, 1}}, {{0, 2}, {1, 2}, {2, 2}}}

Again we can put this into MatrixForm, where the exchange is a bit easier to notice:

```
b2 = MatrixForm[b1]
```

(* And the transpose may be put into matrix form *)

![](img/569f825c09fd7a09537e25a7bcf35cf2_40_0.png)

Now, let's consider the nesting of a Table inside of another table function. Because we have two variables this is easy to do in essence we will be doing the following two steps in one step:

```
Table[{x, y}, {x, 0, 2}]
```

(* Creates pairs with x specified and y left unspecified *)

{{0, y}, {1, y}, {2, y}}

```
Table[%, {y, 0, 2}]
```

(* Takes the last list, % and then specifies y for each x *)

{{{0, 0}, {1, 0}, {2, 0}}, {{0, 1}, {1, 1}, {2, 1}}, {{0, 2}, {1, 2}, {2, 2}}}

Instead of two steps, this is done in one step as follows:

```
Table[Table[{x, y}, {x, 0, 2}], {y, 0, 2}]
```

(* The computation with nested Tables *)

{{{0, 0}, {1, 0}, {2, 0}}, {{0, 1}, {1, 1}, {2, 1}}, {{0, 2}, {1, 2}, {2, 2}}}

We put this into MatrixForm to see it more clearly:

```
a2 = MatrixForm[%]
```

(* Again convert to matrix form *)

(( 0 ) ( 1 ) ( 2 )
( 0 ) ( 0 ) ( 0 )
( 0 ) ( 1 ) ( 2 )
( 1 ) ( 1 ) ( 1 )
( 0 ) ( 1 ) ( 2 )
( 2 ) ( 2 ) ( 2 ))

What is interesting about this, is that the nested Tables gave us the transpose of the matrix that results from the single Table function with two iterators:

```
Table[{x, y}, {x, 0, 2}, {y, 0, 2}]
```

is the transpose of

```
Table[Table[{x, y}, {x, 0, 2}], {y, 0, 2}]
```

We created b2 as the MatrixForm of the transpose of a1, and we created a2 from the nested Tables also in MatrixForm. Mathematica will show us that they are in fact identical:

```
b2 == a2 (* Test if the two matrices are equal, this shows that the nested tables yield the transpose of the two dimensional table. *)
```

True

The script below repeats this process with a slightly more complex case - wherein the function x y is associated with an x and a y value. Again, we see that the nested tables give the transpose of the

```
Table[{x, y, x y}, {x, 0, 2}, {y, 0, 2}]
```

{{0, 0, 0}, {0, 1, 0}, {0, 2, 0}}, {{1, 0, 0}, {1, 1, 1}, {1, 2, 2}}, {{2, 0, 0}, {2, 1, 2}, {2, 2, 4}}

```
MatrixForm[%]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_42_0.png)

```
b = Transpose[%]
```

{{{0, 0, 0}, {1, 0, 0}, {2, 0, 0}}, {{0, 1, 0}, {1, 1, 1}, {2, 1, 2}}, {{0, 2, 0}, {1, 2, 2}, {2, 2, 4}}}

![](img/569f825c09fd7a09537e25a7bcf35cf2_42_1.png)

```
Table[Table[{x, y, x y}, {x, 0, 2}], {y, 0, 2}]
```

{{{0, 0, 0}, {1, 0, 0}, {2, 0, 0}}, {{0, 1, 0}, {1, 1, 1}, {2, 1, 2}}, {{0, 2, 0}, {1, 2, 2}, {2, 2, 4}}}

```
MatrixForm[%]
```
