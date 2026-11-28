
## CHAPTER 13 TEST

Use the following information and Table 13.14 to solve Exercises 3–14. An inspector at a disk-drive manufacturing company has collected 5 samples of 4 disk drives and measured the number of revolutions per minute for each drive.

| Sample | Revolutions per Minute (rpm) | | | |
|---|---|---|---|---|
| 1 | 3600.1 | 3600.4 | 3599.9 | 3599.2 |
| 2 | 3598.9 | 3601.2 | 3600.8 | 3598.7 |
| 3 | 3599.6 | 3600.4 | 3598.2 | 3600.1 |
| 4 | 3599.6 | 3600.4 | 3599.2 | 3601.6 |
| 5 | 3598.6 | 3600.4 | 3600.2 | 3601.4 |

- 34. Determine the mean of the data in Table 13.13.
- 35. Determine the standard deviation of the data in Table 13.13.
- 36. Determine the central line, upper control limit, and lower control limit for a p chart of the data.
- 37. Plot a p chart.
- 1. What is the probability of drawing a red queen from a deck of 52 cards?
- 2. A quality control engineer inspects a random sample of 5 carburetors from each lot of 100 that is ready to be shipped. If such a lot of 100 carburetors contains 2 with a defect, find the probability that the engineer's sample will include only carburetors with no defects.
- 3. Draw a histogram of this data.
- 4. Determine the median of these numbers.
- 5. Determine the quartiles of the numbers in Table 13.14.
- 6. Draw a box plot of the data in Table 13.14.
- 7. Determine the mode of the numbers in Table 13.14.
- 8. Determine the mean of the data in Table 13.14.
- 9. Determine the standard deviation of the data in Table 13.14.
- 10. What percent of the data in Table 13.14 is in the interval [x̄ − s, x̄ + s] for the data in Table 13.14?
- 11. What percent of the data in Table 13.14 is in the interval [x̄ − 2s, x̄ + 2s]?
- 12. Determine the central line, upper control limit, and lower control limit for the mean (x̄).
- 13. Determine the central line, upper control limit, and lower control limit for the range.
- 14. What standard deviation is needed if these hard disks are to satisfy Six Sigma quality standards with 3600 ± 0.03 rpm?

## 14 COMPLEX NUMBERS

![](img/dc317dd5d49b1e251f8b6236a66beb18_701_0.png)

Complex numbers have many important applications in electronics. In Section 14.6, we will see how to use complex numbers to solve problems that involve alternating current.

All the numbers we have used until now have been real numbers. Several times in the history of mathematics, problems developed that people could not solve with the number system they had. These problems led to the invention of new numbers. The first time this happened was when the number 0 had to be invented. Later, negative numbers were needed. Each time, new numbers were invented to allow people to solve new kinds of problems. At last, the set of real numbers was developed, and with it we can solve many problems.

Not all problems, however, can be solved with the real numbers. People learned that they could take the cube root of -1 or -8. We know that $\sqrt[3]{-1} = -1$ because $(-1)^3 = -1$ and that $\sqrt[3]{-8} = -2$ because $(-2)^3 = -8$. But, there is no real number for the square root of -1, or -4, or for the square root of any negative number. People had problems that could be worked only if it were possible to take the square root of a negative number. As a result, they invented the numbers we will begin using with this chapter—the complex numbers. Complex numbers have many important uses in technology. They make it much easier to work with vectors and problems that involve alternating current (ac). We will see many uses for complex numbers as we work through this chapter.

## OBJECTIVES

### AFTER COMPLETING THIS CHAPTER, YOU WILL BE ABLE TO:

- Simplify radicals with negative radicands.
- Write complex numbers in rectangular, polar, trigonometric, and exponential forms.
- Evaluate powers of $j$.
- Find sums, differences, products, quotients, powers, and roots of complex numbers.
- Solve quadratic equations that have complex solutions.
- Perform operations on complex numbers in polar form.
- Solve alternating current problems using complex numbers.

### 14.1 IMAGINARY AND COMPLEX NUMBERS

### IMAGINARY UNIT

As we stated in the chapter introduction, the need for complex numbers arose because people had to solve problems that involved the square roots of negative numbers. In order to solve this dilemma, a new number was invented to correspond to the square root of -1. The name for this number is the imaginary unit, and it is represented by the symbol $j$. Thus, we have

$j = \sqrt{-1}$

Another popular name for the imaginary unit is the $j$ operator.

### NOTE

Many mathematics books use the symbol $i$ instead of $j$. But, because $i$ is used to represent electrical current, people in science and technology use $j$ for the imaginary unit.

One of the basic steps we learn in working with imaginary numbers allows us to represent the square root of a negative number as the product of a real number and the imaginary unit, $j$. The square root of a negative number is called a pure imaginary number and is defined in the following box. Remember, if $b$ is a real number, the symbol $\sqrt{b}$ represents the principal square root of $b$ and is never negative. Thus, $\sqrt{9} = 3$, $\sqrt{25} = 5$, and $\sqrt{\frac{16}{9}} = \frac{4}{3}$.

### PURE IMAGINARY NUMBER

If $b$ is a real number and $b > 0$, then $\sqrt{-b}$ is a pure imaginary number and we have $\sqrt{-b} = \sqrt{(-1)b} = \sqrt{-1}\sqrt{b} = j\sqrt{b}$ where $j = \sqrt{-1}$. We call $j\sqrt{b}$ or $\sqrt{b}j$ the standard form for a pure imaginary number.

### EXAMPLE 14.1

Simplify and express each of the following radicals in the standard form for a pure imaginary number: (a) $\sqrt{-9}$, (b) $\sqrt{-0.25}$, (c) $\sqrt{-3}$, (d) $-\sqrt{-18}$, and (e) $\sqrt{-\frac{4}{9}}$.

### SOLUTIONS

- (a) $\sqrt{-9} = \sqrt{9}\sqrt{-1} = 3j$
- (b) $\sqrt{-0.25} = \sqrt{0.25}\sqrt{-1} = 0.5j$
- (c) $\sqrt{-3} = \sqrt{3}\sqrt{-1} = \sqrt{3}j$
- (d) $-\sqrt{-18} = -\sqrt{18}\sqrt{-1} = -\sqrt{9}\sqrt{2}\sqrt{-1} = -3\sqrt{2}j = -3j\sqrt{2}$
- (e) $\sqrt{-\frac{4}{9}} = \sqrt{\frac{4}{9}}\sqrt{-1} = \frac{\sqrt{4}}{\sqrt{9}}\sqrt{-1} = \frac{2}{3}j$

### NOTE

Many people write the symbol $j$ in front of a radical sign in order to reduce the danger of thinking that it is under the radical. Thus, you might prefer to write the answers to (c) and (d) as $j\sqrt{3}$ and $-3j\sqrt{2}$.

Since $j = \sqrt{-1}$, we have some interesting relationships.

```
j^2 = -1
j^3 = j^2j = (-1)j = -j
j^4 = j^2j^2 = (-1)(-1) = 1
```

Any larger power of $j$ can be reduced to one of these basic four. Thus,

```
j^5 = j^{4+1} = j^4j^1 = 1 \cdot j = j
j^{15} = j^{4+4+4+3} = j^4j^4j^4j^3 = 1 \cdot 1 \cdot 1 \cdot (-j) = -j
```

### NOTE

The powers of $j$ are cyclic, as can be seen above and in the table below.

1 = $j^0$ = $j^4$ = $j^8$ = $j^{12}$ = ...
$j$ = $j^1$ = $j^5$ = $j^9$ = $j^{13}$ = ...
-1 = $j^2$ = $j^6$ = $j^{10}$ = $j^{14}$ = ...
-$j$ = $j^3$ = $j^7$ = $j^{11}$ = $j^{15}$ = ...

This cyclic nature of imaginary numbers and of the trigonometric functions allow us to connect imaginary and complex numbers to cyclic applications, such as alternating electrical current.

We need to be careful when we work with imaginary numbers. Consider the problem $\sqrt{-9}\sqrt{-4}$. We know that $\sqrt{-9} = 3j$ and $\sqrt{-4} = 2j$, so $\sqrt{-9}\sqrt{-4} = (3j)(2j) = 6j^2 = -6$. But, we have gotten used to using the property $\sqrt{a}\sqrt{b} = \sqrt{ab}$. What if we tried to use it on this problem: $\sqrt{-9}\sqrt{-4} = \sqrt{(-9)(-4)} = \sqrt{36} = 6$? If we are going to have a successful set of numbers, we cannot get two different answers when we multiply imaginary numbers.

### CAUTION

Remember that whenever you work with square roots of negative numbers, express each number in terms of $j$ before you proceed.

Thus, the correct answer to $\sqrt{-9}\sqrt{-4}$ is -6.

### MULTIPLICATION OF RADICALS

If $a$ and $b$ are real numbers, then

$\sqrt{a}\sqrt{b} = \sqrt{ab}$ if $a \ge 0$ and $b \ge 0$

If either $a < 0$ or $b < 0$ (or both $a$ and $b$ are negative), then convert the radical to "$j$ form" before multiplying.

### EXAMPLE 14.2

Simplify the following: (a) $(\sqrt{-4})^2$, (b) $\sqrt{-3}\sqrt{-12}$, (c) $\sqrt{2}\sqrt{-8}$, (d) $\sqrt{-0.5}\sqrt{-7}$, and (e) $(2\sqrt{-5})(\sqrt{-7})(3\sqrt{-14})$.

### SOLUTIONS

(a) $(\sqrt{-4})^2 = (2j)^2 = 4j^2 = -4$

(b) $\sqrt{-3}\sqrt{-12} = (j\sqrt{3})(2j\sqrt{3}) = 2j^2\sqrt{3^2} = 2(-1)(3) = -6$

(c) $\sqrt{2}\sqrt{-8} = (\sqrt{2})(j\sqrt{8}) = j\sqrt{16} = 4j$
