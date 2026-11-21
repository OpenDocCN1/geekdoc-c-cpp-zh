
Figure 3-23 Formula extended with AutoFill

![](img/bfb362756a85d7209eea121a5a434438_195_0.png)

Something is wrong with the formulas that calculate the milestone dates. For example, the date for when the first corn kernels appear is January of the next year. To understand why the formulas resulted in incorrect dates, you need to look at the cell references.

## Exploring Cell References

Excel has three types of cell references: relative, absolute, and mixed. Each type of cell reference in a formula is affected differently when the formula is copied and pasted to a new location.

## Understanding Relative References

So far, all of the cell references you have worked with are relative cell references. When a formula includes a relative cell reference, Excel interprets the reference to each cell relative to the position of the cell containing the formula. For example, if cell A1 contains the formula =B1+B2, Excel interprets that formula as “Add the value of the cell one column to the right (B1) to the value of the cell one column to the right and one row down (B2).”

This relative interpretation of the cell reference is retained when the formula is copied to a new location. If the formula in cell A1 is copied to cell A3 (two rows down in the worksheet), the relative references also shift two rows down, resulting in the formula =B3+B4.

Figure 3-24 shows another example of how relative references change when a formula is pasted to new locations in the worksheet. In this figure, the formula =A3 entered in cell D6 displays 10, which is the number entered in cell A3. When pasted to a new location, each of the pasted formulas contains a reference to a cell that is three rows up and three rows to the left of the current cell’s location.

Figure 3-24 Formulas using relative references

![](img/bfb362756a85d7209eea121a5a434438_196_0.png)

This explains what happened when you used AutoFill to copy the formula =B7+O12 in cell B8 into the range B9:B12. The formula in cell B9 became =B8+O13, the formula in cell B10 became =B9+O14, the formula in cell B11 became =B10+O15, and the formula in cell B12 became =B11+O16. In each case, the stage days were added to the date in the previous row, not the original planting date entered in cell B7. As a result, the date calculation for the appearance of the first solid grains was pushed out to January of the following year.

To correct this, you need a cell reference that remains fixed on cell B7 no matter where the formula is pasted. This can be accomplished with an absolute reference.

## Understanding Absolute References

An absolute reference is used for a cell reference that remains fixed even when that formula is copied to a new cell. Absolute references include $ (a dollar sign) before each column and row designation. For example, B8 is a relative reference to cell B8, while $B$8 is an absolute reference to that cell.

Figure 3-25 shows an example of how copying a formula with an absolute reference results in the same cell reference being pasted in different cells regardless of their position compared to the location of the original copied cell. In this example, the formula =$A$3 will always reference cell A3 no matter where the formula is copied to.

Figure 3-25 Formulas using absolute references

![](img/bfb362756a85d7209eea121a5a434438_197_0.png)

Sometimes, you'll want only one part of the cell reference to remain fixed. This requires a mixed cell reference.

## Understanding Mixed References

A mixed cell reference contains both relative and absolute components. For example, a mixed reference for cell A2 can be either $A2 where the column component is absolute and the row component is relative, or it can be entered as A$2 with a relative column component and a fixed row component. A mixed reference “locks” only one part of the cell reference. When you copy and paste a cell with a mixed reference to a new location, the absolute portion of the cell reference remains fixed, and the relative portion shifts along with the new location of the pasted cell.

Figure 3-26 shows an example of using mixed references to complete a multiplication table. The first cell in the table, cell B3, contains the formula =$A3*B$2, which multiplies the first column entry (cell A3) by the first row entry (cell B2), returning 1. When this formula is copied to another cell, the absolute portions of the cell references remain unchanged, and the relative portions of the references change. For example, if the formula is copied to cell E6, the first mixed cell reference changes to $A6 because the column reference is absolute and the row reference is relative, and the second cell reference changes to E$2 because the row reference is absolute and the column reference is relative. The result is that cell E6 contains the formula =$A6*E$2 and returns a value of 16. Other cells in the multiplication table are similarly modified so that each entry returns the multiplication of the intersection of the row and column headings.

Figure 3-26 Formulas using mixed references

mixed cell reference that fixes the column reference for the first term and the row reference for the second term

![](img/bfb362756a85d7209eea121a5a434438_198_0.png)

when copied to the B3:F7 range, the fixed references remain unchanged and relative references are shifted

![](img/bfb362756a85d7209eea121a5a434438_198_1.png)

values returned by each formula

![](img/bfb362756a85d7209eea121a5a434438_198_2.png)

## Changing Cell References in a Formula

You can quickly switch a cell reference from relative to absolute or mixed. Rather than retyping the formula, you can select the cell reference in Edit mode and then press the F4 key. As you press the F4 key, Excel cycles through the different reference types— starting with the relative reference, followed by the absolute reference, then to a mixed reference with an absolute row component followed by a mixed reference with an absolute column component.

To calculate the correct stage dates in the Growth worksheet, you will change the formula in cell B8 to use an absolute reference to cell B7 and then use AutoFill to copy that formula into range B9:B12.

## To correct the stage dates formulas with absolute cell references:

- 1. Double-click cell B8 to select it and enter Edit mode.
- 2. In cell B8, double-click the B7 reference to select it, and then press the F4 key. Excel changes the formula in cell B8 to =$B$7+O12.
- 3. Press the Enter key to enter the formula and enter Edit mode.
- 4. Click cell B8 to select it, and then drag the fill handle over the range B8:B12. Figure 3-27 shows the revised dates for the different stages of corn growth.

![](img/bfb362756a85d7209eea121a5a434438_199_0.png)

The revised dates for the different stages of the corn maturation are much more reasonable. For example, the date on which solid grains first appear is 8/9/2017, which is more in line with Jane’s experience.

## Problem Solving: When to Use Relative, Absolute, and Mixed References

Part of effective workbook design is knowing when to use relative, absolute, and mixed references. Use relative references when you want to apply the same formula with input cells that share a common layout or pattern. Relative references are commonly used when copying a formula that calculates summary statistics across columns or rows of data values. Use absolute references when you want your copied formulas to always refer to the same cell. This usually occurs when a cell contains a constant value, such as a tax rate, that will be referenced in formulas throughout the worksheet. Mixed references are seldom used other than when creating tables of calculated values such as a multiplication table in which the values of the formula or function can be found at the intersection of the rows and columns of the table.

Calendar days are one way of predicting crop growth, but Jane knows that five days of hot weather will result in more rapid growth than five mild days. A more accurate method to estimate growth is to calculate the crop's Growing Degree Days (GDD), which take into account the range of daily temperatures to which the crop is exposed. GDD is calculated using the formula

```
GDD = (T_max + T_min) / 2 - T_base
```

where T_max is the daily high temperature, T_min is the daily low temperature, and T_base is a baseline temperature for the region. For corn growing in Iowa, T_min and T_max are limited to the temperature range 50°F to 86°F with a baseline temperature of 50°F. The limits are necessary because corn does not appreciably grow when the temperature falls below 50°F, nor does a temperature above 86°F increase the rate of growth.

Jane already retrieved meteorological data containing sample low and high temperatures for each day of the growing season in the Cascade, Iowa, region. She stored the limits of the corn's T_min, T_max, and T_base values in the Growth worksheet in the range N5:N8. You will use these values to calculate each day's GDD value for corn growth.

## To calculate the GDD value:

- 1. Click cell G5, and then type the formula =MAX(E5, $O$7) to set the T_min value to either that day's minimum temperature or to 50°F, whichever is larger.
- 2. Press the Tab key. The formula returns a value of 50.
- 3. In cell H5, type the formula =MIN(F5, $O$8) to set the T_max value to that day's maximum temperature or to 86°F, whichever is smaller, and then press the Tab key. The formula returns a value of 52.
- 4. In cell I5, enter the formula =(G5+H5)/2-$O$6 to calculate that day's GDD value using the T_base value of 50°F stored in cell O6. The formula returns 1.0, indicating that the GDD value for that day is 1.
- 5. Select the range G5:I5, and then drag the fill handle down to row 163. Figure 3-28 shows the first several rows of GDD values for the corn crop's history.
