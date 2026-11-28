
## PROPERTIES OF SUMMATION NOTATION

If \(a\) is a constant, then we have the following properties of summation notation:

\[
\sum_{k=1}^{n} ak = a\sum_{k=1}^{n} k
\]

\[
\sum_{k=1}^{n} a = na
\]

\[
\sum_{k=1}^{n} (x_k+y_k) = \sum_{k=1}^{n} x_k + \sum_{k=1}^{n} y_k
\]

### EXAMPLE 20.20

Evaluate \(\sum_{k=0}^{3} \frac{2^k}{3k-5}\).

### SOLUTION

\[
\sum_{k=0}^{3} \frac{2^k}{3k-5}
= \frac{2^0}{3\cdot 0-5} + \frac{2^1}{3\cdot 1-5} + \frac{2^2}{3\cdot 2-5} + \frac{2^3}{3\cdot 3-5}
\]

\[
= \frac{1}{-5} + \frac{2}{-2} + \frac{4}{1} + \frac{8}{4}
\]

\[
= -\frac{1}{5} - 1 + 4 + 2
\]

\[
= 4\frac{4}{5}
\]

## PARTIAL SUMS

Informally speaking, the expression \(\sum_{k=1}^{n} a_k\) directs us to find the “sum” of the terms \(a_1, a_2, a_3, \dots, a_n\). To carry out this process, we proceed as follows. We let \(S_n\) denote the **sum of the first \(n\) terms** of the series. Thus,

\[
S_1 = a_1
\]

\[
S_2 = a_1 + a_2
\]

\[
S_3 = a_1 + a_2 + a_3
\]

\[
\vdots
\]

\[
S_n = a_1 + a_2 + a_3 + \cdots + a_n = \sum_{k=1}^{n} a_k
\]

The number \(S_n\) is called the \(n\)th partial sum of the series. The sequence \(S_1, S_2, S_3, \dots, S_n\) is called the *sequence of partial sums*.

### EXAMPLE 20.21

Find the first five partial sums of the series \(\sum_{k=1}^{n} k^2\).

### SOLUTION

\[
S_1 = 1^2 = 1
\]

\[
S_2 = 1^2 + 2^2 = 5
\]

\[
S_3 = 1^2 + 2^2 + 3^2 = 14
\]

\[
S_4 = 1^2 + 2^2 + 3^2 + 4^2 = 30
\]

\[
S_5 = 1^2 + 2^2 + 3^2 + 4^2 + 5^2 = 55
\]

## ARITHMETIC SERIES

Now let’s look at the series formed from the two special sequences that we studied in Section 20.2. An arithmetic sequence has a first term of \(a_1\) and a common difference \(d\). The sum of the first \(n\) terms of an arithmetic sequence is the \(n\)th partial sum of the sequence:

\[
S_n = a_1 + (a_1+d) + (a_1+2d) + (a_1+3d) + \cdots + [a_1+(n-1)d] \quad (1)
\]

If we write the \(n\)th term \(a_n\) first, then \(S_n\) could be written as

\[
S_n = a_n + (a_n-d) + (a_n-2d) + (a_n-3d) + \cdots + [a_n-(n-1)d] \quad (2)
\]

If we add the corresponding terms of equations (1) and (2), we get

\[
2S_n = (a_1+a_n) + (a_1+a_n) + (a_1+a_n) + (a_1+a_n) + \cdots + (a_1+a_n)
\]

The right-hand side has \(n\) terms that are all the same, \(a_1+a_n\). Thus, we have the following sum \(S_n\) of the first \(n\) terms of an arithmetic sequence.

### SUM OF FIRST \(n\) TERMS OF AN ARITHMETIC SEQUENCE

The sum \(S_n\) of the first \(n\) terms of an arithmetic sequence is

\[
S_n = \frac{n(a_1+a_n)}{2}
\]

where \(a_1\) is the first term and \(a_n\) is the \(n\)th term.

### EXAMPLE 20.22

Find the sum of the first eight terms of the arithmetic sequence \(3, 8, 13, 18, 23, 28, 33, 38, \dots\).

### SOLUTION

We will use the formula \(S_n = \frac{n(a_1+a_n)}{2}\) with \(n=8\), \(a_1=3\), and \(a_8=38\).

\[
S_8 = \frac{8(3+38)}{2} = 164
\]

### EXAMPLE 20.23

Find the sum of the first 14 terms of the arithmetic sequence \(9, 3, -3, \dots\).

### SOLUTION

In this sequence, \(d=-6\), \(a_1=9\), and \(n=14\). From Section 20.2, we know that

\[
a_{14} = a_1 + (14-1)d
\]

\[
= 9 + 13(-6)
\]

\[
= -69
\]

We can now find the sum of the first 14 terms.

\[
S_{14} = \frac{14(a_1+a_{14})}{2}
\]

\[
= \frac{14(9-69)}{2}
\]

\[
= -420
\]

The sum of the first 14 terms of this sequence is \(-420\).

## GEOMETRIC SERIES

Now let’s see if we can develop a similar formula for the first \(n\) terms of a geometric series. The sum of the first \(n\) terms of a geometric sequence is

\[
S_n = a_1 + a_1r + a_1r^2 + a_1r^3 + \dots + a_1r^{n-1} \quad (3)
\]

Multiplying both sides of equation (3) by \(r\), we get

\[
rS_n = a_1r + a_1r^2 + a_1r^3 + a_1r^4 + \dots + a_1r^{n-1} + a_1r^n \quad (4)
\]

If we subtract equation (4) from equation (3), we get

\[
S_n - rS_n = a_1 - a_1r^n
\]

Factoring each side, \(S_n(1-r) = a_1(1-r^n)\), and solving for \(S_n\), we have the following formula for the first \(n\) terms of a geometric sequence.

![](img/dc317dd5d49b1e251f8b6236a66beb18_976_0.png)

### SUM OF FIRST \(n\) TERMS OF A GEOMETRIC SEQUENCE

The sum \(S_n\) of the first \(n\) terms of a geometric sequence is

\[
S_n = a_1 \frac{1-r^n}{1-r}
\]

where \(a_1\) is the first term and \(r\) is the common ratio.

### EXAMPLE 20.24

Find the sum of the first 10 terms of the geometric sequence \(4, -8, 16, -32, \dots\).

### SOLUTION

In this sequence, \(a_1=4\), \(r=-2\), and \(n=10\).

\[
S_{10} = 4\left(\frac{1-(-2)^{10}}{1-(-2)}\right)
\]

\[
= 4\left(\frac{1-1{,}024}{3}\right)
\]

\[
= 4\left(\frac{-1{,}023}{3}\right)
\]

\[
= -1{,}364
\]

The sum of the first 10 terms of \(4-8+16-32+\cdots\) is \(-1{,}364\).

### EXAMPLE 20.25

Find the sum of the geometric series \(\frac{1}{2}+\frac{1}{3}+\frac{2}{9}+\cdots+\frac{1}{2}\left(\frac{2}{3}\right)^8\).

### SOLUTION

In this series, \(a_1=\frac{1}{2}\), \(r=\frac{2}{3}\), and \(n=9\).

\[
S_9 = \frac{1}{2}\left(\frac{1-\left(\frac{2}{3}\right)^9}{1-\frac{2}{3}}\right)
= \frac{1}{2}\left(\frac{1-\frac{512}{19{,}683}}{1-\frac{2}{3}}\right)
= \frac{1}{2}\left(\frac{\frac{19{,}171}{19{,}683}}{\frac{1}{3}}\right)
= \frac{57{,}513}{39{,}366}
\]

\[
\approx 1.46
\]

## AN APPLICATION OF THE GEOMETRIC SERIES

One application of the geometric series deals with compound interest. Suppose you deposit \$100 in a savings account that pays 4% compounded annually. The amount of money after 1 year would be

\[
100 + 100(0.04) = 100 + 4 = \$104
\]

After 2 years the amount would be

\[
104 + 104(0.04) = 104 + 4.16 = \$108.16
\]

As you can see, the amount after each year forms a geometric sequence

\[
100 + 104 + 108.16 + \cdots
\]

where \(a_1=100\) and \(r=1.04\). Thus \(r=1+i\), where \(i\) is the interest rate. From this, we get the formula for compound interest.

## COMPOUND INTEREST

\[
A = P(1+i)^n
\]

where \(A\) is the amount after \(n\) interest periods, \(P\) is the principal or initial amount invested, and \(i\) is the interest rate per interest period expressed as a decimal.

Thus \(A\) is similar to \(S_n\). Since the initial investment is \(P\), this formula begins with \(n=0\).

The interest rate is given for the interest period. This means that in order to determine \(i\), you must divide the annual interest rate by the number of interest periods. An 8% interest rate compounded quarterly (four times a year) would have \(i=0.08/4=0.02\). (Remember \(8\%=0.08\).) If the 8% interest rate was compounded monthly, or 12 times a year, then \(i=0.08/12=0.0067\).

**NOTE** In Section 12.1, we gave a compound interest formula \(A=P(1+r/k)^{kt}\). The formula above, \(A=P(1+i)^n\), is the same formula with \(i=r/k\) and \(n=kt\). Here we used \(A=P(1+i)^n\) to make it easier to see it as a geometric series.

## APPLICATION BUSINESS

### EXAMPLE 20.26

If \$100 is deposited in a savings account paying 6% annually, what is the amount after 1 year if interest is compounded (a) quarterly, or (b) monthly?

### SOLUTION

We will use \(A=P(1+i)^n\) in both parts with \(P=100\).

(a) Since interest is compounded quarterly

\[
i = 0.06/4 = 0.015 \quad \text{and} \quad n=4
\]

\[
A = 100(1+0.015)^4
\]

\[
= 106.14
\]

The total is \$106.14 at the end of 1 year.

(b) In this example, the interest is compounded monthly, so

\[
i = 0.06/12 = 0.005 \quad \text{and} \quad n=12
\]

\[
A = 100(1.005)^{12}
\]

\[
= 106.17
\]

The total is \$106.17 at the end of 1 year.

## APPLICATION BUSINESS

### EXAMPLE 20.27

Suppose the money in Example 20.26 were left in the savings account for 4 more years (a total of 5). What would it then be worth?

### SOLUTION

(a) At quarterly compounding, \(i\) is still \(0.015\), but \(n\) is now \(4\times 5\) (4 times a year for 5 years).

\[
A = 100(1.015)^{20}
\]

\[
= 134.69
\]

(b) At monthly compounding, \(i=0.005\) and \(n=12\times 5=60\).

\[
A = 100(1.005)^{60} = 134.89
\]

The totals are \$134.69 if the money is compounded quarterly for 5 years and \$134.89 if it is compounded monthly.

## EXERCISE SET 20.3

In Exercises 1–4, write the first four terms of the indicated series.

- 1. \(\sum_{k=1}^{20} 3\left(\frac{1}{2}\right)^k\)
- 2. \(\sum_{n=1}^{50} [4+(n-1)3]\)
- 3. \(\sum_{n=0}^{20} (-1)^n \frac{3^n}{n+1}\)
- 4. \(\sum_{k=1}^{60} (-1)^k\)

In Exercises 5–12, evaluate the given sum.

- 5. \(\sum_{k=1}^{5} (k-3)\)
- 6. \(\sum_{k=0}^{4} (2k+1)\)
- 7. \(\sum_{k=1}^{6} k^2\)
- 8. \(\sum_{k=2}^{8} \frac{k+2}{(k-1)k}\)
- 9. \(\sum_{n=1}^{5} n^3\)
- 10. \(\sum_{n=1}^{8} \frac{(-1)^n(n^2+1)}{n}\)
- 11. \(\sum_{i=3}^{8} \frac{2^i}{3i+1}\)
- 12. \(\sum_{i=0}^{7} \frac{(-1)^{i+1}(i+1)^2}{2i+1}\)

In Exercises 13–28, determine whether the terms of the given series form an arithmetic or geometric series and find the indicated sum.

- 13. \(3+6+9+12+\cdots; S_{10}\)
- 14. \(5+1-3+\cdots; S_{12}\)
- 15. \(1+2+4+\cdots; S_8\)
- 16. \(\frac{1}{2}+2+8+\cdots; S_6\)
- 17. \(-6-2+2+\cdots; S_{12}\)
- 18. \(1-\frac{1}{2}+\frac{1}{4}+\cdots; S_{10}\)
- 19. \(0.5+0.75+1.0+\cdots; S_{20}\)
- 20. \(0.5+0.2+0.08+\cdots; S_{15}\)
- 21. \(\frac{1}{2}-\frac{1}{4}+\frac{1}{12}+\cdots; S_{16}\)
- 22. \(0.4+0.04+0.004+\cdots; S_6\)
- 23. \(0.4+1.6+2.8+\cdots; S_{14}\)
- 24. \(16+8+4+\cdots; S_{10}\)
- 25. \(2\sqrt{3}+6+6\sqrt{3}+\cdots; S_{15}\)
- 26. \(\sqrt{5}+10+20\sqrt{5}+\cdots; S_{12}\)
- 27. \(3+9+27+\cdots; S_8\)
- 28. \(5-25+125-\cdots; S_{10}\)

Solve Exercises 29–36.

- 29. **Physics** A ball is dropped to the ground from a height of 80 m, and each time it bounces 80% as high as it did on the previous bounce. How far has it traveled when it hits the ground the fourth time? The 10th time?
- 30. **Physics** A pendulum swings a distance of 50 m initially from one side to the other. After the first swing, each swing is only 0.8 of the distance of the previous swing. What is the total distance covered by the pendulum in 10 swings?
- 31. **Construction** The end of a gable roof is in the shape of a triangle. If the span is 32 ft (as shown in Figure 20.6), the height of the gable is 8 ft, and the studs are placed every 16 in., what is the total length of the studs?

![](img/dc317dd5d49b1e251f8b6236a66beb18_979_0.png)
