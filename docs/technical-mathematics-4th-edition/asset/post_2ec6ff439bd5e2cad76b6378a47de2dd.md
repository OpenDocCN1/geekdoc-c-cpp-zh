
## LOGARITHMIC FUNCTION

A logarithmic function is any function of the form:
\( f(x) = \log_b x \)
where \( x > 0, b > 0 \), and \( b \neq 1 \). If \( y = \log_b x \), then \( x = b^y \). The number represented by \( b \) is called the *base*.

Since \( y = \log_b x \) is equivalent to \( b^y = x \), we can express each logarithm in exponential form.

### EXAMPLE 12.13

Use the fact that \( y = \log_b x \) is equivalent to \( b^y = x \) to rewrite each logarithm in exponential form.

| Logarithmic form | Exponential form |
|---|---|
| (a) \( \log_5 125 = 3 \) | \( 5^3 = 125 \) |
| (b) \( \log_7 49 = 2 \) | \( 7^2 = 49 \) |
| (c) \( \log_2 128 = 7 \) | \( 2^7 = 128 \) |
| (d) \( \log_5 (\frac{1}{25}) = -2 \) | \( 5^{-2} = \frac{1}{25} \) |
| (e) \( \log_2 0.125 = -3 \) | \( 2^{-3} = 0.125 = \frac{1}{8} \) |
| (f) \( \log_8 16 = \frac{4}{3} \) | \( 8^{4/3} = 16 \) |
| (g) \( \log_b 1 = 0 \) | \( b^0 = 1 \) |

Remember that for any function \( f \) with an inverse \( f^{-1} \), we have the following relationship:

\( f(f^{-1}(x)) = x \text{ and } f^{-1}(f(x)) = x \)

This leads to the following important properties.

## TWO PROPERTIES OF LOGARITHMS

If \( f(x) = b^x \) and \( f^{-1}(x) = \log_b x \), then we see that
\( b^{\log_b x} = x \text{ and } \log_b b^x = x \)

Figure 12.9 shows the graph of \( y = 2^x \). The line \( y = x \) is shown as a dashed line. The reflection of \( y = 2^x \) in the line \( y = x \) is shown by the colored curve and is the graph of \( y = \log_2 x = f^{-1}(2^x) \).
This is a rather awkward method to graph the curve of \( y = \log_b x \). Let's find another way to evaluate \( \log_b x \) so that we can set up a table of values and plot points, and to connect the points to sketch the graph.

![](img/dc317dd5d49b1e251f8b6236a66beb18_628_0.png)

**Figure 12.9**

## COMMON LOGS; NATURAL LOGS

There is another way to evaluate log x, but the ease of doing it depends on the base of the logarithm. There are two bases that are used most often. These are 10 and e. Logarithms that have a base of 10 are called common logs and those with a base of e are called natural logs.

Because the bases 10 and e are used so often, they have special symbols. The symbol log, written with no indicated base, shows that common logs, or base 10 logs, are being used. If natural logs are involved, the symbol ln is used.

There are three major ways to find the values of a logarithm. These ways include a calculator, a computer, and a table. We will explain how to use a calculator and a spreadsheet to find the logarithm of a number. Tables are seldom used today. If, or when, you need to use a table of logarithms, you should carefully read the instructions for its use.

## FINDING LOGS WITH A CALCULATOR

Look at your calculator. It probably has two keys on it that we have seldom used. One key is LOG, and the other is LN. Now, since log₁₀ x means log x, we can use the LOG key to determine log₁₀ x. Similarly, we can use the LN key to determine values of logₑ x = ln x.

### EXAMPLE 12.14

Use a calculator to evaluate (a) log 2, (b) log 100, (c) log 9.53, (d) ln 2, (e) ln 12.4, (f) ln 1, and (g) ln 32.4.

### SOLUTIONS

| | PRESS | DISPLAY |
|---|---|---|
| (a) | LOG 2 ENTER | 0.3010299957 |
| (b) | LOG 100 ENTER | 2 |
| (c) | LOG 9.53 ENTER | 0.9790929006 |
| (d) | LN 2 ENTER | 0.6931471806 |
| (e) | LN 12.4 ENTER | 2.517696473 |
| (f) | LN 1 ENTER | 0 |
| (g) | LN 32.4 ENTER | 3.478158423 |

## FINDING LOGS WITH A SPREADSHEET

On a spreadsheet, LOG() returns log₁₀ and LN() returns logₑ of the number in parentheses.

### EXAMPLE 12.15

Use a spreadsheet to evaluate (a) log 2, (b) log 1000, (c) log 12.725, (d) ln 14.75, (e) ln 1, and (f) ln 2.71826.

### SOLUTION

The keystrokes and the results are shown in Figure 12.10.

| | A | B | C | D |
|---|---|---|---|---|
| 1 | | Function | Enter | Result |
| 2 | (a) | log 2 | =LOG(2) | 0.30103 |
| 3 | (b) | log 1000 | =LOG(1000) | 3 |
| 4 | (c) | log 12.725 | =LOG(12.725) | 1.104658 |
| 5 | (d) | ln 14.75 | =LN(14.75) | 2.691243 |
| 6 | (e) | ln 1 | =LN(1) | 0 |
| 7 | (f) | ln 2.71826 | =LN(2.71826) | 0.999992 |

**Figure 12.10**

## LOGS OF DIFFERENT BASES

Now we see that we can use a calculator or spreadsheet to help us get values of ln x and log x. We can also use calculators and computers to help us find the value of log_b x. To do this, we use the following relationship.

![](img/dc317dd5d49b1e251f8b6236a66beb18_630_0.png)

The relationship \(\log_b x = \frac{\ln x}{\ln b}\) seems to be an unusual one. It uses some properties of logarithms that we will learn in Section 12.4. But, it works! In fact, it works for any base _a_ of the logarithms on the right-hand side. So, it is true that \(\log_b x = \frac{\log_a x}{\log_a b}\). Since \(5^3 = 125\), we know \(\log_5 125 = 3\). By this formula, \(\log_5 125 = \frac{\ln 125}{\ln 5}\) should also be 3. Try it on your calculator.

| PRESS | DISPLAY |
|---|---|
| 125 LN | 4.8283137 |
| ÷ 5 LN | 1.6094379 |
| = | 3 |

With a spreadsheet, LOG(a) returns log₁₀ a and LOG(a, b) returns \( \log_b a \).

### EXAMPLE 12.16

Use a spreadsheet to evaluate (a) \( \log_5 125 \) and (b) \( \log_9 12,863.2 \).

**SOLUTION** The keystrokes and the results are shown in Figure 12.11.

| | A | B | C | D |
|---|---|---|---|---|
| 1 | | Function | Enter | Result |
| 2 | (a) | \( \log_5 125 \) | =LOG(125,5) | 3 |
| 3 | (b) | \( \log_9 12,863.2 \) | =LOG(12863.2,9) | 4.306399 |

**Figure 12.11**

### EXAMPLE 12.17

Plot the graphs of \(\log x\), \(\ln x\), and \(\log_2 x\).

**SOLUTION** A table of values follows and the graphs of the functions are shown in Figure 12.12.

![](img/dc317dd5d49b1e251f8b6236a66beb18_631_0.png)

| x | 0.50 | 1 | 1.50 | 2.00 | 2.50 | 3.00 | 3.50 | 4.00 | 4.50 | 5.00 | 5.50 | 6.00 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| \(\log x\) | -0.30 | 0 | 0.18 | 0.30 | 0.40 | 0.48 | 0.54 | 0.60 | 0.65 | 0.70 | 0.74 | 0.78 |
| \(\ln x\) | -0.69 | 0 | 0.41 | 0.69 | 0.92 | 1.10 | 1.25 | 1.39 | 1.50 | 1.61 | 1.70 | 1.79 |
| \(\log_2 x\) | -0.43 | 0 | 0.25 | 0.43 | 0.57 | 0.68 | 0.78 | 0.86 | 0.93 | 1.00 | 1.06 | 1.11 |

**Figure 12.12**

Notice that all three curves cross the x-axis at the point \((1, 0)\). If you look back at Example 12.14(f) or Example 12.15(e), you will see that \(\log_b 1 = 0\). All logarithmic curves cross the x-axis at the point \((1, 0)\).

## EXERCISE SET 12.3

In Exercises 1–10, rewrite each logarithm in exponential form.

- 1. \(\log_6 216 = 3\)
- 2. \(\log_9 6,561 = 4\)
- 3. \(\log_4 16 = 2\)
- 4. \(\log_7 16,807 = 5\)
- 5. \(\log_{1/7} \frac{1}{49} = 2\)
- 6. \(\log_{1/2} \frac{1}{64} = 6\)
- 7. \(\log_2 \frac{1}{32} = -5\)
- 8. \(\log_3 \frac{1}{243} = -5\)
- 9. \(\log_9 2,187 = \frac{7}{2}\)
- 10. \(\log_8 2,048 = \frac{11}{3}\)

In Exercises 11–20, rewrite each exponential in logarithmic form.

- 11. \(5^4 = 625\)
- 12. \(3^5 = 243\)
- 13. \(2^7 = 128\)
- 14. \(4^3 = 64\)
- 15. \(7^3 = 343\)
- 16. \(11^2 = 121\)
- 17. \(5^{-3} = \frac{1}{125}\)
- 18. \(3^{-5} = \frac{1}{243}\)
- 19. \(4^{7/2} = 128\)
- 20. \(125^{5/3} = 3,125\)

In Exercises 21–32, use a calculator, spreadsheet, or computer to evaluate each of these logarithms.

- 21. \(\ln 5\)
- 22. \(\ln 19\)
- 23. \(\ln 4.751\)
- 24. \(\ln 35.62\)
- 25. \(\log 4\)
- 26. \(\log 23\)
- 27. \(\log 12.67\)
- 28. \(\log 78.143\)
- 29. \(\log_5 8\)
- 30. \(\log_3 20\)
- 31. \(\log_{12} 16.4\)
- 32. \(\log_8 691.45\)

In Exercises 33–39, make a table of values and sketch the graph of each function.

- 33. \(f(x) = \ln x\)
- 34. \(g(x) = \log x\)
- 35. \(h(x) = \log_2 x\)
- 36. \(k(x) = \log_3 x\)
- 37. \(f(x) = \log_{12} x\)
- 38. \(g(x) = \log_{1/2} x\)
- 39. \(h(x) = \log_{1/4} x\)

Solve Exercises 40–44.

- 40. Seismology The Richter scale used to be used to measure the magnitude of earthquakes. The formula for the Richter scale is R = log I, where R is the Richter number, and I is the intensity of the earthquake. Express the Richter scale in exponential form.
- 41. Acoustical engineering The decibel (dB) scale is used for sound intensity. This scale is used because the response of the human ear to sound intensity is not proportional to the intensity. The intensity, I₀ = 10⁻¹² W/m² (watts/m²), is just audible and so is given a value of 0 dB. A sound 10 times more intense is given the value 10 dB; a sound 100 = 10² times more intense than 0 dB is given the value 20 dB. Continuing in this manner gives the formula: β = 10 log (I/I₀) where β is the intensity in decibels and I is the intensity in W/m². (a) Express the decibel scale in exponential notation. (b) What is the intensity in decibels of a sound that measures 10⁻⁷ W/m²? (c) What is the intensity of a heavy truck passing a pedestrian at the side of a road if the sound wave intensity of the truck I is 10⁻³ W/m²?
- 42. Land management To plan for the future needs of a city, the city engineer uses the function: P(t) = 47,000 + 9,000 ln (0.7t + 1) to estimate the population t years from now. (a) What is the city's current population? (b) What is the expected population in 10 years? (c) How long will it be until the population reaches 75,000?
- 43. Forestry The yield, Y, in total ft³/acre, of thinned stands of yellow poplar can be predicted by the equation: ln Y = 5.36437 - 101.16296S⁻¹ - 22.00048A⁻¹ + 0.97116 ln BA where S is the site index, A is the current age of the trees, and BA is the basal area. What is the predicted yield of a 40-year-old stand growing on a site with an index of 110 and a basal area of 90 ft² per acre?
- 44. Computer technology In designing a PC board, the impedance of a trace depends on the trace width, conductor thickness, and PC board material in a strip-line configuration, as shown by the equation: Z₀ = 87 / (√(εᵣ + 1.4) ln (6H / (0.8W + t))) Solve this equation for t.
- 45. Seismology The Richter scale described in Exercise 40 has been replaced with the moment magnitude scale (\(M_w\)) that is given by \(M_w = (\log E - 9) / 1.5\), where E is the energy, in joules, released by the earthquake. Express the moment magnitude scale in exponential form.
- 46. Seismology The 2010 earthquake in Haiti was a 7.0-magnitude quake. The 2011 earthquake in Japan measured 9.0. How much stronger was the earthquake in Japan than the one in Haiti?

## [ IN YOUR WORDS ]

- 47. Explain how the graph of a logarithmic function differs from that of an exponential function.
- 48. (a) What are common logarithms? (b) What are natural logarithms? (c) How are common logarithms and natural logarithms alike and how are they different?
