
## EXAMPLE 16.62

Use complements to determine 9BD5.021₁₆ - 75.70F₁₆.

SOLUTION Since the minuend has two places to the right of the hexadecimal point and the subtrahend has three, we add a zero at the right of the minuend to make it 9BD5.0210₁₆. We add two zeros at the left of the subtrahend to make it 0075.70F₁₆. These changes make the subtraction now read 9BD5.0210₁₆ - 0075.70F₁₆.

The 15's complement of the subtrahend is FF8A.8F0₁₆, so its 16's complement is FF8A.8F1₁₆:

| Replace subtrahend with 16's complement | Add and drop the leading 1 |
| :--- | :--- |
| 9BD5.0210₁₆ + FF8A.8F1₁₆ | 9BD5.0210₁₆ + FF8A.8F1₁₆ |
| | 9B5F.911₁₆ |

Dropping the leading 1, we see that 9BD5.021₁₆ - 75.70F₁₆ = 9B5F.911₁₆.

## THE RGB COLOR MODEL

The standard color model used on the Internet is the RGB model. RGB stands for red, green, and blue. Each of these three colors is represented by a decimal value from 0 to 255 or the hexadecimal values 00 to FF. Each color is normally expressed in the form #RRGGBB, where RR, GG, and BB represent the hexadecimal digits for the amount of red, green, and blue. Zero indicates the absence of a particular color, and 255 (or the hex value FF) indicates the maximum use of that color.

## APPLICATION ELECTRONICS

## EXAMPLE 16.63

What are the RGB color representations for red, blue, and green?

SOLUTION The color red would use the maximum amount of red color and none of the colors green and blue. Thus, red is indicated by #FF0000. Blue uses the maximum amount of blue color and none of the colors red and green. Thus, blue is indicated by #0000FF. You would expect that green would use the maximum amount of green color and none of the colors red and blue. But, the color indicated by #00FF00 is called lime. Green is indicated by #008000.

## EXERCISE SET 16.6

In Exercises 1-8, determine each of the hexadecimal sums.

- 1. 509₁₆ + 201₁₆
- 2. B2A7₁₆ + 903₁₆
- 3. CB 9755₁₆ + 8 E3A4₁₆
- 4. FA BCAB₁₆ + 7BEAB₁₆
- 5. 7F6 248A₁₆ + 96 DB87₁₆
- 6. 753 1ECA₁₆ + DF 9758₁₆
- 7. 53 E782₁₆ + 72 10C5₁₆ + 95 217D₁₆
- 8. 19 735C₁₆ + 7 DD1B₁₆ + 97 B834A₁₆ + 531A 95E7₁₆

In Exercises 9–12, determine the 16's complement of each of the hexadecimal numbers.

- 9. DA75₁₆
- 10. 7 F006₁₆
- 11. 345 1289₁₆
- 12. 1101.101₁₆

In Exercises 13–28, (a) determine the 16's complement of each subtrahend and (b) use the 16's complement to solve each of the following subtraction exercises.

- 13. A101₁₆ - 1901₁₆
- 14. 67324₁₆ - 2 8107₁₆
- 15. 47 0101₁₆ - 18 2D59₁₆
- 16. A04 DF57₁₆ - 70B E379₁₆
- 17. 1C5 077A₁₆ - F8 5B27₁₆
- 18. F3CA 9537₁₆ - EC9 96BE₁₆
- 19. 759B 0D37₁₆ - A7 3679₁₆
- 20. 32E 85FA₁₆ - FD 972C₁₆
- 21. 756E.573₁₆ - 3C49.48A₁₆
- 22. C472.A73₁₆ - A7B1.95D₁₆
- 23. 50AC.8B23₁₆ - 10E.07D₁₆
- 24. 1069.5683₁₆ - 78.579₁₆
- 25. 75E8.91₁₆ - 457.2B5₁₆
- 26. 3DB1.753₁₆ - EF.5846₁₆
- 27. 5B734.AF2₁₆ - 8E9.7BA1₁₆
- 28. D377.12A₁₆ - D368.10A5₁₆

## [IN YOUR WORDS]

- 29. Information technology HTML specifies 16 color names that can be used to define a color in an HTML attribute. These colors were originally picked because they were the standard 16 colors supported by the Windows VGA palette. What are these 16 colors and the hexadecimal code for each color?
- 30. Write a definition of the 16's complement of a hexadecimal number and explain how it is determined.
- 31. Explain how the 16's complement of a hexadecimal number differs from its 15's complement.
- 32. Write a short explanation telling how hexadecimal numbers differ from decimal numbers.

## CHAPTER 16 REVIEW

### IMPORTANT TERMS AND CONCEPTS

- Base
- BCD or binary-coded decimal
- Binary
- Integer
- Number
- Number system
- Point
- Bit
- Byte
- Digit
- Diminished radix complement
- Gigabyte
- Hexadecimal (or hex) number system
- Information technology
- IP address
- Kilobyte
- Megabyte
- Method of remainders
- Nibble
- Octal number system
- Octet
- Radix
- Radix complement
- Repeated division
- Repeated multiplication
- Router
- Subnet masking
- Terabyte
- Word
- Word length

## REVIEW EXERCISES

In Exercises 1–4, write each decimal number in expanded form.

- 1. 8531
- 2. 27,478
- 3. 53.194
- 4. 3.08

In Exercises 5–8, write each binary number in expanded form.

- 5. 1 0011₂
- 6. 11 1001₂
- 7. 11.0101₂
- 8. 101.0011₂

In Exercises 9–12, write each octal number in expanded form.

- 9. 7452₈
- 10. 3206₈
- 11. 502.16₈
- 12. 4271.35₈

In Exercises 13–16, write each hexadecimal number in expanded form.

- 13. A72₁₆
- 14. B5E3₁₆
- 15. 7F0D₁₆
- 16. 30B.80C₁₆

In Exercises 17–20, convert each decimal number to (a) its binary equivalent, (b) its octal equivalent, and (c) its hexadecimal equivalent.

- 17. 5,716
- 18. 927
- 19. 32.8
- 20. 185.40625

In Exercises 21–24, convert (a) each binary number to its hexadecimal equivalent, or (b) each hexadecimal number to its binary equivalent.

- 21. 1010 1101.0110 1₂
- 22. 111 0011.11₂
- 23. F4.3C₁₆
- 24. 2D9.10B₁₆

In Exercises 25–32, determine each of the indicated sums.

- 25. 1101₂ + 101₂
- 26. 11 0101₂ + 1 1001₂
- 27. 1011.0101₂ + 101.111₂
- 28. 11 1111.0111₂ + 11.1011₂ + 1101.1101₂
- 29. 7905₁₆ + 8867₁₆
- 30. A7 09BE₁₆ + 69 FC4C₁₆
- 31. A4B.83F7₁₆ + DF.B99₁₆
- 32. 7A3.45C8₁₆ + ED7.47BE₁₆ + 4FD8.736₁₆

In Exercises 33–36, (a) determine the 2’s complement of each subtrahend, and (b) use the 2’s complement to solve each of the following subtraction exercises.

- 33. 1101₂ - 1010₂
- 34. 11 0101₂ - 1 1010₂
- 35. 10 1011.0101₂ - 1 1001.101₂
- 36. 110 1001.011₂ - 1 1101.1011₂

In Exercises 37–40, (a) determine the 16’s complement of each subtrahend, and (b) use the 16’s complement to solve each of the following subtraction exercises.

- 37. A392₁₆ - 7B9C₁₆
- 38. 52 D2C1₁₆ - E F5C7₁₆
- 39. 93 A425.B1₁₆ - C D796.A7₁₆
- 40. A2 2734.0B5₁₆ - C95D.7E₁₆

Solve Exercises 41–43.

- 41. **Information technology** Determine the dot-decimal version of the IPv4 address 11110100.01001001.10101101.10001100.
- 42. **Information technology** Determine the binary version of the IPv4 dot-decimal address 250.3.27.133.
- 43. **Information technology** Translate the following sentence into octal ASCII code: Mathematics: The queen of the sciences.

## CHAPTER 16 TEST

- 1. Write the decimal number 3057.26 in expanded form.
- 2. Write the number 101 1011.01₂ in expanded form.
- 3. Convert the decimal number 5701.625 to (a) its binary equivalent, (b) its octal equivalent, and (c) its hexadecimal equivalent.
- 4. Convert the binary number 101 1011.01₂ to its hexadecimal equivalent.
- 5. Convert the binary number 1111 1001.001₂ to its octal equivalent.
- 6. Convert the hexadecimal number 2F8.C7₁₆ to its binary equivalent.
- 7. What is the 2’s complement of 1011.011₂?
- 8. What is the 16’s complement of 13F4.3C₁₆?

Solve Exercises 9–14.

- 9. 11101₂ + 101₂
- 10. A37B₁₆ + 4 BF58₁₆
- 11. 1011.0101₂ - 101.111₂
- 12. B3 2B5C₁₆ - 6 FC7E₁₆
- 13. 5312.B7₁₆ - FD3.E92₁₆
- 14. Determine the binary version of the IPv4 dot-decimal address 155.13.207.33.

## 17 HIGHER-DEGREE EQUATIONS

![](img/dc317dd5d49b1e251f8b6236a66beb18_856_0.png)

Package designers often need to design a box that will hold a specific volume. In Section 17.3, we will see how to design such a box made from a given sheet of material.

Most of the equations that we have solved have been linear or quadratic equations, or systems of linear equations. We were able to solve higher-degree equations when they could be factored. It seems, however, that most equations do not factor. When you get to equations of degree higher than two, there is no easy formula, such as the quadratic formula, to help solve them. In this chapter, we will explore some methods for solving polynomial equations of a degree higher than two.
