+   4. In the Sum_range box, type EquipTbl[Value] to enter the range of data to sum, and then press the Tab key.
+   5. In the Criteria_range1 box, enter EquipTbl[Status] and then press the Tab key. This will include the status for all equipment in the EquipTbl table.
+   6. In the Criteria1 box, type “A” to specify active equipment, and then press the Tab key.
+   7. In the Criteria_range2 box, enter EquipTbl[Life] for the range referencing the life of the equipment, and then press the Tab key.
+   8. In the Criteria2 box, type “2” to specify the life of the equipment. All conditions are complete. See Figure B-17.

![](bbox=[0.22, 0.3, 0.88, 0.55])

+   9. Click the OK button. The formula =SUMIFS(EquipTbl[Value],EquipTbl[Status],"A",EquipTbl[Life],"2") appears in the formula bar, and $2,395 appears in cell D11.
+   10. Copy the formula from cell D11 to the range D12:D13.
+   11. In cell D12, change the second criteria argument from “2” to “5”. The formula =SUMIFS(EquipTbl[Value],EquipTbl[Status],"A",EquipTbl[Life],"5") appears in the formula bar, and $54,378 appears in cell D12.
+   12. In cell D13, change the second criteria argument to “>5”. The formula =SUMIFS(EquipTbl[Value],EquipTbl[Status],"A",EquipTbl[Life],">5") appears in the formula bar, and $194,805 appears in cell D13.

Next, you will calculate the average value of active equipment based on the life of the equipment. You will use the AVERAGEIFS function to do this.