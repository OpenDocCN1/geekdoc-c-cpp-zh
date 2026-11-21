Fit a straight line through the data points, and then plot this line along with the sample voltages. According to your straight line, determine at what time the voltage would be 5.

+   8. Write a script that will generate a vector of 10 random integers, each in the range 0 to 100. If the integers are evenly distributed in this range, then when arranged in order from lowest to highest, they should fall on a straight line. To test this, fit a straight line through the points and plot both the points and the line with a legend. For example, when tested, the random integers might be 95 23 61 49 89 76 46 2 82 44

and the plot might look like the one in Figure 15.9.

![](bbox=[0.17, 0.35, 0.63, 0.63])

# FIGURE 15.9 Straight line curve fit to random integers

+   9. Write a function that will receive data points in the form of x and y vectors. If the lengths of the vectors are not the same, then they can’t represent data points, so an error message should be printed. Otherwise, the function will fit a polynomial of a random degree through the points, and will plot the points and the resulting curve with a title specifying the degree of the polynomial. The degree of the polynomial must be less than the number of data points, n, so the function must generate a random integer in the range from 1 to n – 1 for the polynomial degree.

+   10. Temperature readings were performed every hour (starting at 1 pm, but the end time could vary) and stored in a vector called readings. Write a function called halftime that receives this vector as an argument and uses a quadratic interpolation (second order) to determine what the temperature was every half hour between the actual recorded temperatures. The function then plots, on one graph, the original temperature