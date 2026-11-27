![](bbox=[0.22, 0.11, 0.76, 0.38])

FIGURE 12.45 Results tab with controls and associated names.

to a list of selectable options. Because these are related to their corresponding dimensionless drag coefficients, Cd, we create a table on a separate worksheet of the workbook. It is not necessary to use a separate worksheet, but it is convenient from an organizational perspective. Figure 12.46 shows this worksheet. The worksheet tab (and worksheet itself) is named Proj Type, and the table has two named ranges. The shape range contains just the projectile types, and the shapeCd range includes the types and the drag coefficient values. We will use the latter in a table lookup.

With a shape table in place on the Proj Type worksheet, we can adjust the Properties window of the ListBox by entering “shape” for the RowSource property. When the userform is displayed, it will then present the list with the up-down

![](bbox=[0.28, 0.71, 0.65, 0.86])

FIGURE 12.46 New worksheet named Proj Type with two named ranges, shape and shapeCd.