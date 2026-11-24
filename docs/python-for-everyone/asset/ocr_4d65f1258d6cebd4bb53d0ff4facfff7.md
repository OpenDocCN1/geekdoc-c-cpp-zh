# ANSWERS TO SELF-CHECK QUESTIONS

1. One possible answer is
bottlesPerCase = 8

You may choose a different variable name or a different initialization value, but your variable should have type int.

2. There are two errors:
- You cannot have spaces in variable names.
- There are about 33.81 ounces per liter, not 28.35.

3. unitPrice = 1.95
quantity = 2

4. print("Total price:", unitPrice * quantity)

5. Change the declaration of cansPerPack to
cansPerPack = 4

6. Its value is modified by the assignment statement.

7. Assignment would occur when one car is replaced by another in the parking space.

8. interest = balance * percent / 100

9. sidelength = sqrt(area)

10. 4 / 3 * pi * radius ** 3

11. 172 and 9

12. It is the second-to-last digit of n. For example, if n is 1729, then n / 10 is 172, and (n / 10) % 10 is 2.

13. pairs = (totalWidth - tileWidth) // (2 * tileWidth)
tileWidth = 1 + 2 * pairs
gap = (totalWidth -
tiles * tileWidth) / 2.0

14. Now there are groups of four tiles (gray/white/gray/black) following the initial black tile. Therefore, the algorithm is now
number of groups = integer part of (total width - tile width) / (4 * tile width)
number of tiles = 1 + 4 * number of groups

15. Clearly, the answer depends not only on whether the row and column numbers are even or odd, so let's first take the remainder after dividing by 2. Then we can enumerate all expected answers:

| Row % 2 | Column % 2 | Color |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

In the first three entries of the table, the color is simply the sum of the remainders. In the fourth entry, the sum would be 2, but we want a zero. We can achieve that by taking another remainder operation:
color = (row % 2) + (column % 2)) % 2

16. In nine years, the repair costs increased by $1,400. Therefore, the increase per year is $1,400 / 9 = $156. The repair cost in year 3 would be $100 + 2 x $156 = $412. The repair cost in year n is $100 + n x $156. To avoid accumulation of roundoff errors, it is actually a good idea to use the original expression that yielded $156, that is,
Repair cost in year n = 100 + n x 1400 / 9

17. The pseudocode follows easily from the equations:
bottom volume = pi x r1^2 x h1
top volume = pi x r2^2 x h2
middle volume = pi x (r1^2 + r1 x r2 + r2^2) x h3 / 3
total volume = bottom volume + top volume + middle volume

Measuring a typical wine bottle yields
r1 = 3.6, r2 = 1.2, h1 = 15, h2 = 7.3, h3 = 6
(all in centimeters). Therefore,
bottom volume = 610.73
top volume = 31.67
middle volume = 135.72
total volume = 778.12

The actual volume is 750 ml, which is close enough to our computation to give confidence that it is correct.

18. The length is 14. The space counts as a character.

19. title.replace("Python Pro", "")

20. title = title + "ming"

21. Hi

22. age = int(input("How old are you? "))