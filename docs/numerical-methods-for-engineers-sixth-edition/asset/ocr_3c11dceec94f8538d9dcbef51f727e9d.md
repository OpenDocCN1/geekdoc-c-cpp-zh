![](bbox=[0.316, 0.063, 0.706, 0.363])

# FIGURE PT.6
The use of rectangles, or strips, to approximate the integral.

area. This number multiplied by the area of each box provides a rough estimate of the total area under the curve. This estimate can be refined, at the expense of additional effort, by using a finer grid.

Another commonsense approach is to divide the area into vertical segments, or strips, with a height equal to the function value at the midpoint of each strip (Fig. PT.6). The area of the rectangles can then be calculated and summed to estimate the total area. In this approach, it is assumed that the value at the midpoint provides a valid approximation of the average height of the function for each strip. As with the grid method, refined estimates are possible by using more (and thinner) strips to approximate the integral.

Although such simple approaches have utility for quick estimates, alternative numerical techniques are available for the same purpose. Not surprisingly, the simplest of these methods is similar in spirit to the noncomputer techniques.

For differentiation, the most fundamental numerical techniques use finite divided differences to estimate derivatives. For data with error, an alternative approach is to fit a smooth curve to the data with a technique such as least-squares regression and then differentiate this curve to obtain derivative estimates.

In a similar spirit, numerical integration or quadrature methods are available to obtain integrals. These methods, which are actually easier to implement than the grid approach, are similar in spirit to the strip method. That is, function heights are multiplied by strip widths and summed to estimate the integral. However, through clever choices of weighting factors, the resulting estimate can be made more accurate than that from the simple strip method.

As in the simple strip method, numerical integration and differentiation techniques utilize data at discrete points. Because tabulated information is already in such a form, it is naturally compatible with many of the numerical approaches. Although continuous functions are not originally in discrete form, it is usually a simple proposition to use the given equation to generate a table of values. As depicted in Fig. PT.6, this table can then be evaluated with a numerical method.