```
13 if (digit == 1) return "one";
14 if (digit == 2) return "two";
15 if (digit == 3) return "three";
16 if (digit == 4) return "four";
17 if (digit == 5) return "five";
18 if (digit == 6) return "six";
19 if (digit == 7) return "seven";
20 if (digit == 8) return "eight";
21 if (digit == 9) return "nine";
22 return "";
23 }
```

```
24 /**
25 * Turns a number between 10 and 19 into its English name.
26 *
27 * @param number an integer between 10 and 19
28 * @return the name of the given number ("ten" ... "nineteen")
29 */
30 string teen_name(int number)
31 {
32 if (number == 10) return "ten";
33 if (number == 11) return "eleven";
34 if (number == 12) return "twelve";
35 if (number == 13) return "thirteen";
36 if (number == 14) return "fourteen";
37 if (number == 15) return "fifteen";
38 if (number == 16) return "sixteen";
39 if (number == 17) return "seventeen";
40 if (number == 18) return "eighteen";
41 if (number == 19) return "nineteen";
42 return "";
43 }
```

```
45 /**
46 * Gives the name of the tens part of a number between 20 and 99.
47 *
48 * @param number an integer between 20 and 99
49 * @return the name of the tens part of the number ("twenty" ... "ninety")
50 */
51 string tens_name(int number)
52 {
53 if (number >= 90) return "ninety";
54 if (number >= 80) return "eighty";
55 if (number >= 70) return "seventy";
56 if (number >= 60) return "sixty";
57 if (number >= 50) return "fifty";
58 if (number >= 40) return "forty";
59 if (number >= 30) return "thirty";
60 if (number >= 20) return "twenty";
61 return "";
62 }
```

```
63 /**
64 * Turns a number into its English name.
65 *
66 * @param number a positive integer < 1,000
67 * @return the name of the number (e.g. "two hundred seventy four")
68 */
69 string int_name(int number)
70 {
71 int part = number; // The part that still needs to be converted
72 string name; // The return value
```