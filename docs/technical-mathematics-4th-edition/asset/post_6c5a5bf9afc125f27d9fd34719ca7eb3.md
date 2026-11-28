
taking the average of the values at each end of the intervals. The next table gives the approximate values at the midpoints of these intervals.

| $x^*$ | 25 | 75 | 125 | 175 | 225 | 275 | 325 | 375 | 425 | 475 | 525 | 575 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $y^*$ | 88 | 132 | 180 | 200 | 200 | 195 | 190 | 190 | 185 | 180 | 180 | 180 |

As before, we use our formula for approximating the area and obtain

\( A \approx (y_1^* + y_2^* + y_3^* + \cdots + y_{12}^*) \Delta x \)

\( = (88 + 132 + 180 + 200 + 200 + 195 + 190 + 190 + 185 + 180 + 180 + 180)(50) \)

\( = (2,100)(50) \)

\( = 105,000 \)

Thus, we see that the area of this parking lot is approximately 105,000 ft$^2$.

## APPLICATION ENVIRONMENTAL SCIENCE

## EXAMPLE 22.13

Table 22.6 gives the change in the annual domestic fuel consumption, in billion gallons, of all motor vehicles in the United States for selected years from 1979 through 2007. Each change is from the immediate prior year. Thus, the change of 6.0 billion gallons given for 1999 means that this was a change of 6.0 billion gallons from 1998. (a) Use the rectangle method to approximate the area under this curve. (b) Use Simpson’s rule to approximate the area under this curve. (c) If a total of 119.2 billion gallons of fuel was consumed in 1979, how many gallons were consumed in 2007?

**TABLE 22.6** Annual Change in U.S. Motor Vehicle Fuel Consumption, 1979–2007

| Year | 1979 | 1981 | 1983 | 1985 | 1987 | 1989 | 1991 | 1993 | 1995 | 1997 | 1999 | 2001 | 2003 | 2005 | 2007 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Change in fuel consumption (billion gal) | 3.0 | −0.5 | 2.7 | 2.6 | 2.3 | 1.8 | −2.2 | 4.4 | 3.0 | 3.0 | 6.0 | 1.9 | 1.3 | 1.3 | 1.1 |

## SOLUTIONS

(a) To use the rectangular method we need to find the midpoint of each of these intervals. As in Examples 22.11 and 22.12 we will approximate the lengths at the midpoints by taking the average of the values at the end of each interval. Table 22.7 gives the approximate values, \( y_i^* \), at the midpoint of these intervals.

### EXAMPLE 22.13 (Cont.)

| Year | 1980 | 1982 | 1984 | 1986 | 1988 | 1990 | 1992 | 1994 | 1996 | 1998 | 2000 | 2002 | 2004 | 2006 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Consumption (y*) | 1.25 | 1.1 | 2.65 | 2.45 | 2.05 | -0.2 | 1.1 | 3.7 | 3.0 | 4.5 | 3.95 | 1.6 | 1.3 | 1.2 |

Once again we use our formula for approximating the area and obtain

\( A \approx (y_1^* + y_2^* + y_3^* + \cdots + y_{14}^*)\Delta t \)

\( = (1.25 + 1.1 + 2.65 + 2.45 + 2.05 - 0.2 + 1.1 + 3.7 + 3.0 + 4.5 + 3.95 + 1.6 + 1.3 + 1.2)(2) \)

\( = (29.65)(2) = 59.3 \)

Thus, we see that, according to the rectangular approximation method, the total change in fuel consumption was about 59.3 billion gallons.

(b) In Simpson's rule, the width of the interval, \( h \), is the same as the \( \Delta x \) in the rectangular method. Here, since the independent variable is time, we have used \( t \) rather than \( x \). The values for \( y \) come from the original data in Table 22.6.

\( A_s \approx \frac{\Delta t}{3}(y_0 + 4y_1 + 2y_2 + 4y_3 + \cdots + 2y_{12} + 4y_{13} + y_{14}) \)

\( = \frac{2}{3}(3.0 + 4(-0.5) + 2(2.7) + 4(2.6) + 2(2.3) + 4(1.8) + 2(-2.2) + 4(4.4) + 2(3.0) + 4(3.0) + 2(6.0) + 4(1.9) + 2(1.3) + 4(1.3) + 1.1) \)

\( = \frac{2}{3}(88.3) \approx 58.9 \)

Thus, we see that, according to Simpson's rule, the total change in fuel consumption was about 58.9 billion gallons.

(c) We are given the information that 119.2 billion gallons of fuel were consumed in 1979. According to the rectangular method, 119.2 + 59.3 = 178.5 billion gallons were consumed in 2007. The result from Simpson’s rule predicts that 119.2 + 58.9 = 178.1 billion gallons were consumed in 2007. The actual consumption in 2007 was 178.1 billion gallons.

## EXERCISE SET 22.2

In Exercises 1–10, find the area under the graph of the function from \( a \) to \( b \) using the method described in this section. The value of \( n \) in each problem indicates the number of segments into which you should divide the interval.

- 1. \( f(x) = 3x + 2; a = 1, b = 7, n = 6 \)
- 2. \( g(x) = 7 - 4x; a = -4, b = 1, n = 5 \)
- 3. \( h(x) = x^2 + 1; a = 0, b = 3, n = 6 \)
- 4. \( k(x) = 3x^2 - 2; a = 1, b = 3, n = 4 \)
- 5. \( j(x) = 4x^2 + 3x - 5; a = 1, b = 5, n = 8 \)
- 6. \( m(x) = x^2 + 2; a = -1, b = 2, n = 6 \)
- 7. \( f(x) = 16 - x^2; a = -2, b = 4, n = 8 \)
- 8. \( g(x) = 4x - x^3; a = 0, b = 2, n = 10 \)
- 9. \( h(x) = 3x^2 - 2x + 7; a = -5, b = -1, n = 8 \)
- 10. \( k(x) = x^4 - 3; a = 2, b = 4, n = 8 \)

In Exercises 11–12, find the approximate area under the curve defined by graphing the sets of experimental data.

| x | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|
| y | 4.2 | 3.9 | 3.8 | 4.0 | 3.5 | 3.4 | 3.9 | 4.1 | 4.3 |

| x | 1.00 | 1.25 | 1.50 | 1.75 | 2.00 | 2.25 | 2.50 |
|---|---|---|---|---|---|---|---|
| y | 16.32 | 16.48 | 16.73 | 16.42 | 16.38 | 16.29 | 16.25 |

Solve Exercises 13–20.

- **13. Business** The marginal profit for a certain type of coat is given by \( P'(x) = 78 - 0.8x \) dollars per coat, where \( x \) is the number of coats produced and sold weekly. The profit for the first \( n \) coats that are produced and sold is determined by finding the area under the graph of \( P' \) from \( a = 0 \) to \( b = n \). What is the profit for the first 40 coats produced and sold?
- **14. Environmental Science** The level of pollution in San Juan Pedro Bay, due to a sewage spill, is estimated to be \( f(t) = \frac{1200t}{\sqrt{t^2 + 10}} \) parts per million, where \( t \) is the time in days since the spill occurred. Find the total amount of pollution during the first 5 days of the oil spill by using the method described in this section and 10 divisions.
- **15. Electronics** The charge on a capacitor in milli- under the graph of \( f(t) = 0.6t^2 - 0.2t^3 \) from \( t = 1 \) to \( t = 3 \). Estimate the charge on this capacitor by using the method described in this section and eight divisions.
- **16. Ecology** A town wants to drain and fill the swamp shown in Figure 22.18.

![](img/dc317dd5d49b1e251f8b6236a66beb18_1044_0.png)

(a) What is the surface area of the swamp? (b) If the swamp has an average depth of 6 ft, how many cubic yards of dirt will it take to fill the “hole” that is left after the swamp is drained?

- **17. Transportation** Table 22.8 shows the speed in feet/s (fps) of a Porsche 911 Carrera as it accelerated from a standing start.

| Time (s) | 0 | 1.5 | 3.0 | 4.5 | 6.0 | 7.5 | 9.0 | 10.5 | 12.0 | 13.5 | 15.0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Speed (fps) | 0 | 34.6 | 60.0 | 79.4 | 95.0 | 108.3 | 120.2 | 131.0 | 140.4 | 147.3 | 150.4 |

- (a) Plot these 11 points on a graph. Connect the points to make a broken-line graph. Make sure that you indicate the units for each axis.
- (b) Use the rectangular method to approximate the area under this graph. What unit should be applied to this area?
- (c) Use the trapezoidal rule to approximate the area under this graph.
- (d) Use Simpson’s rule to approximate the area under this graph.

- 18. Transportation Table 22.9 shows the speed in feet/s (fps) of a Dodge Viper GTS as it accelerated from a standing start.

| Time (s) | 0 | 1.5 | 3.0 | 4.5 | 6.0 | 7.5 | 9.0 | 10.5 | 12.0 | 13.5 | 15.0 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Speed (fps) | 0 | 35.5 | 66.1 | 91.9 | 113.2 | 130.4 | 144.3 | 155.7 | 165.7 | 175.6 | 186.8 |

(a) Plot these 11 points on a graph. Connect the points to make a broken-line graph. Make sure that you indicate the units for each axis.

(b) Use the rectangular method to approximate the area under this graph. What unit should be applied to this area?

(c) Use the trapezoidal rule to approximate the area under this graph.

(d) Use Simpson’s rule to approximate the area under this graph.

- 19. Environmental science Table 22.10 shows the atmospheric concentration (in ppm) of carbon dioxide (CO2) every 5 years from 1960 to 2005.

| Year | 1960 | 1965 | 1970 | 1975 | 1980 | 1985 | 1990 | 1995 | 2000 | 2005 |
|---|---|---|---|---|---|---|---|---|---|---|
| Concentration (ppm) | 317 | 320 | 326 | 331 | 339 | 346 | 354 | 361 | 369 | 380 |

Use the rectangular method to approximate the total change in atmospheric concentration of carbon dioxide (CO2) from 1960 to 2005.

- 20. Recreation Use the rectangular approximation method to determine the area of the golf green in Figure 22.19.

![](img/dc317dd5d49b1e251f8b6236a66beb18_1045_0.png)

## [ IN YOUR WORDS ]

- 21. Describe how to use the procedures of this chapter to find the area of an irregular-shaped region.
- 22. What changes would you have to make in the procedures of this chapter if the rectangles were not all the same width?
- 23. Use the procedures described in Example 22.12 on an irregular-shaped region such as a parking lot or a lake to determine its area.
- 24. The paragraph following Example 22.11 gave our earlier results to this problem when we used trapezoidal and Simpson’s rules. The trapezoidal rule and the rectangular method gave the same result. Explain why they are the same.
