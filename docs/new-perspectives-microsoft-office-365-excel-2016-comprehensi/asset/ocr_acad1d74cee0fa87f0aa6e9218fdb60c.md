# Figure B-16 Summary of the equipment with a two-year life

![](bbox=[0.245, 0.135, 0.875, 0.545])

+   9. Copy the formula from cell C11 to the range C12:C13.
+   10. In cell C12, change the second criteria argument from “2” to “5”. The criteria specify a life of five years. The formula =COUNTIFS(EquipTbl[Status],“A”, EquipTbl[Life],“5”) appears in the formula bar, and 11 appears in cell C12.
+   11. In cell C13, change the second criteria argument from “2” to “>5”. The criteria specify a life of greater than five years. The formula =COUNTIFS(EquipTbl[Status],“A”,EquipTbl[Life],“>5”) appears in the formula bar, and 17 appears in cell C13.

Next, you will calculate the total value of the active equipment based on the life of the equipment. To do this, you will use the SUMIFS function.

# To calculate the total value of active equipment based on the life of the equipment:

+   1. Select cell D11, and then click the Insert Function button fx next to the formula bar. The Insert Function dialog box opens.
+   2. Click the Or select a category arrow, and then click Math & Trig.
+   3. In the Select a function box, click SUMIFS, and then click the OK button. The Function Arguments dialog box opens.