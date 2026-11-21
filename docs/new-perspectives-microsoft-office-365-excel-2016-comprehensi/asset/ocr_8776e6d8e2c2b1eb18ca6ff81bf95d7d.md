# Review Assignments

Data File needed for the Review Assignments: Service.xlsx

The replacement plan analysis was helpful to Sally. But before Sally makes any decisions on which equipment is to be replaced, she wants an additional analysis about how many times each piece of equipment has been serviced. You will perform advanced filtering tasks that focus on items with service contracts in the Field garage that have been serviced more than five times. Complete the following:

+   1. Open the **Service** workbook located in the Excel B > Review folder included in your Data Files, and then save the workbook as **Sallys Service** in the location specified by your instructor.
+   2. In the Documentation worksheet, enter your name and the date.
+   3. In the Equipment worksheet, copy the field names in the range A6:J6 to the range A1:J1, and make sure row 1 has the same formatting as row 6. This establishes the criteria for advanced filtering.
+   4. Enter the And criteria to select equipment at the Field garage that has been serviced more than five times.
+   5. Enter the Or criteria to select any Trimmer/Edger that has reached Max Service.
+   6. Filter the data in the EquipTbl table based on the criteria you entered. (_Hint:_ Check the criteria range to make sure that the proper range is selected.)
+   7. In the Equipment Summary worksheet, enter criteria for equipment at the Broad, Field, and Oak garages and whether they have reached Max Service in the ranges G5:H6, G9:H10, G14:H15, J5:K6, J9:K10, and J14:K15.
+   8. In the range C5:D7, enter the DAVERAGE function using the criteria you entered in the criteria ranges to calculate the average value of equipment that has reached its max service at each garage and that has available service at each garage.
+   9. In the range C11:C13, enter the COUNTIFS function using EquipTbl Status equal to A and the specified Times Serviced values. For example, cell C11 Times Serviced < 5 cell C12 will have Times Serviced = 5, and cell C13 will have Times Serviced > 5.
+   10. In the range D11:D13, enter the SUMIFS function using EquipTbl Status equal to A and the specified Times Serviced values.
+   11. In the range E11:E13, enter the AVERAGEIFS function using EquipTbl Status equal to A and the specified Times Serviced values.
+   12. Save the workbook, and then close it.