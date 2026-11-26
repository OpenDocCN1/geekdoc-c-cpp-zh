
## Hands on 14.1 - Selecting a group of bits

![](img/570d1241c963f2cc16893c13be889b10_438_0.png)

Write and test a function

```
unsigned int fieldSelect(unsigned int word,
                           unsigned int position,
                           unsigned int size);
```

returning the field consisting of size bits at the position of the word word. The field should be returned at the extreme right place of the word. Write a function that puts the field back in its original place.

The function described in the Hands on 1 can be described in a single statement. In short, the function returns

```
word >> (position + 1 - size)
& (~0 << size);
```

Let us start by analyzing what happens on line 3. First of all, the NOT of 0 creates a word in which all bits are equal to 1. Subsequently, this word is shifted size bits to the left, by means of the shift operator (<< size). In this way we obtain a word with size zeros on the right and all other bits equal to one. The other NOT operation (also on line 3) computes the complement of one of these bits, thus creating a word with, on the right, size ones and all other bits equal to zero. This is the mask we use to extract the field of our interest. The mask has the correct length and selects the rightmost bits. We still need to select the correct field; this is done on line 1, where we move the field of our interest. The AND operation on line 2 applies the mask and stores precisely the desired field.

## Hands on 14.2 - Bit rotation

![](img/570d1241c963f2cc16893c13be889b10_438_1.png)

Write and test a function

```
unsigned int rotate(unsigned int word,
                      unsigned int direction,
                      unsigned int size);
```

performing a cyclic shift of size bits in the word word.

The bits leaving the word word on one side should re-enter it on the other side. The variable direction allows us to rotate to the right (for example, if direction = 0) or to the left (for example, if direction = 1). The function returns the new, rotated word.

## Hands on 14.3 - The bits of a float

![](img/570d1241c963f2cc16893c13be889b10_439_0.png)

Write a function that prints the values of the bits of a word of the float type. Test it with various values: positive, negative, integer, simple and non-simple rational fractions. Can you interpret the role of all 32 bits? This is a case where a union may come in handy.

## 14.3 A small multiple adder of bits

We want to discuss an extremely simple example showing how C is able to act on single bits and how to use these in parallel, with few elementary logical statements, to perform various operations (in our simple example we consider additions). Logical statements (applied to bits) are typically much more efficient than the usual operations between integers. This is an additional advantage together with the fact that a single group of statements acts on many variables. Let us see how this works in detail.

We consider binary variables \(\eta_i\), which take the values 0 or 1. Each of these variables can be stored in a single bit of memory. We now want to add two of these variables and we need to perform this operation for a large number of couples of variables. For example, we want to know whether, in each one of many couples of telephone exchanges needed to guarantee redundancy, both are working (this is the optimal situation), one of the two is broken (in this case we immediately need to perform a quick maintenance operation) or both are broken (this is a very bad case). The sum \(\eta_1 + \eta_2\) is necessarily equal to 0, 1 or 2, as the two operands are either 0 or 1. A variable which can take three possible values can be stored in two bits. The fourth and last representable value with two bits, 3, is not allowed.

In a word consisting of 32 bits we can store 16 such results. Even more crucial is the fact that, using words of 32 bits and a single group of elementary operations, we can compute 16 such additions at the same time. We only perform logical, single bit operations and no additions between integers, as the formers are often more efficient.

We choose an unsigned type of 32 bits (and with a sizeof we check whether the type really occupies 32 bits!). In each variable of this type, we store 16 Boolean variables, indicated by \(\eta_j^{(i)}\), where \(i\) takes the values 1 or 2 and characterizes the operand, and \(j\) characterizes the bit. The bit $b_0$ (the rightmost one) contains $\eta_1^{(0)}$, the next bit, $b_1$, equals 0. Continuing in this way bit $b_2$ contains $\eta_1^{(1)}$, $b_3$ equals 0, up to $b_{30}$ containing $\eta_1^{(15)}$ and $b_{31}$ has value 0. A variable $a$ defined in this way equals

$a = 0 \eta_1^{(15)} \dots 0 \eta_1^{(1)} 0 \eta_1^{(0)}$ ;

where the symbols following each other do not indicate they are multiplied, but rather indicate the positional order in which they are stored in the 32 bits composing the word a. In other words, we can write

$a = \begin{bmatrix} 0 & \begin{Bmatrix} 0 \\ 1 \end{Bmatrix} \end{bmatrix} \dots \begin{bmatrix} 0 & \begin{Bmatrix} 0 \\ 1 \end{Bmatrix} \end{bmatrix} \begin{bmatrix} 0 & \begin{Bmatrix} 0 \\ 1 \end{Bmatrix} \end{bmatrix}$ .

In each couple of bits, the left bit is equal to 0, while the right one has value 0 or 1.

Again interpreting the sequence of symbols as the order in which they are written in the word, and not as a multiplication, the second operand can be written as follows:

$b = 0 \eta_2^{(15)} \dots 0 \eta_2^{(1)} 0 \eta_2^{(0)}$ .

To compute the sum of the 16 bits contained in a and the 16 variables of b, we want to use bitwise comparative operations. The possible results of each of these additions, in decimal, are

$0 + 0 = 0 ; 0 + 1 = 1 + 0 = 1 ; 1 + 1 = 2$ .

Instead, in binary and explicitly writing both bits involved in the sum, we have

$00 + 00 = 00 ; 00 + 01 = 01 + 00 = 01 ; 01 + 01 = 10$ .

This last result is important, since it tells us when we have to “carry” a one to an upper bit: the low order bit is set to 0, but a 1 is carried to the high order bit of the two bit word. If we just consider the low order bit of the word, we find the following rule:

$0 + 0 = 0 ; 0 + 1 = 1 + 0 = 1 ; 1 + 1 = 0$ with a 1 which is to be carried.

Ignoring the carrying problem, this rule corresponds exactly to the truth table of the XOR operation. Thus, the low order bit of the result can be determined with a simple XOR.

How can we determine the value of the bit that we will carry? We saw we need to carry a 1 if and only if both of the to be summed bits are equal to 1. So, obviously we need to use the AND operation, giving 1 if both bits in input are 1, and 0 otherwise. The bit supplied by the AND is then shifted by one position to the left by means of a shift operator.

In short, the operation we want to perform, is given by:

```
((a & b) << 1) | (a ^ b);
```

as should be clear by now. The XOR operation determines the low order bit, the AND determines the bit that will be carried, the shift moves the latter to where it belongs and the OR merges the two words. There can be no conflicts, because in one of the two words all even bits are zero, while in the other all odd bits are zero.

Let us reexamine how we can build and test this adder, highlighting the important steps.

- We start by creating 16 couples of random numbers, with the value 0 or 1. Remember that, even if this is just a test and the quality of the random numbers is not essential, this operation should, as is always the case with random numbers, be performed *well*. Thus, we need to use a good random number generator with a long period and choose the value 0 if the random number lies in the first half of the possible values and the value 1 otherwise. We define these variables $r_\alpha^{(i)}$, with $\alpha = 0, 1$ and $i = 0, \dots, 15$.

- We print the couple of numbers and their sums computed in the usual way.

- We "wrap" the two groups of 16 variables in two variables of the `unsigned int` type consisting of 32 bits each:

$$A_\alpha \equiv \sum_{i=0}^{15} \left( r_\alpha^{(i)} << (2i) \right),$$

for $\alpha = 0, 1$.

- We use our small Boolean adder (we use the $\oplus$ to indicate the operator applying this type of addition) to calculate the sum

$$B = A_0 \oplus A_1 .$$

- We unwrap $B$ and print the results, i.e., the 16 words

$$R^{(i)} \equiv (B >> (2i)) \& 3 .$$

The mask which in decimal equals 3 in binary equals 11 and the bitwise AND operation selects the two rightmost bits of the word.
