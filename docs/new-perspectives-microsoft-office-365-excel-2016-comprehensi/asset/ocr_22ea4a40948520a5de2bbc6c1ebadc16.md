# Using Advanced Filters

Advanced filtering displays a subset of the rows in an Excel table or a range of data that match the criteria you specify. With advanced filtering, you specify the filter criteria in a separate range. Advanced filtering enables you to perform Or conditions across multiple fields, such as the criteria Sally wants to use to find equipment that is eligible for replacement. You can also use advanced filtering to create complex criteria using functions and formulas. For example, Sally could use advanced filtering to find all equipment that is past its use date, has exceeded its maximum service, and needs to be replaced.

Sally created a workbook that contains an Excel table named Equipment to store the data for all of the equipment. For each piece of equipment, she has listed the description, date acquired, life (in years), end-of-use date (calculated using the date acquired and life), garage location, status, times serviced, maximum service, and current value. You will open Sally’s workbook and filter the equipment data to identify which equipment is eligible for replacement.

+   To open and review Sally's workbook:
+   1. Open the Equip workbook located in the ExcelB > Module folder included with your Data Files, and then save the workbook as Sallys Equipment in the location specified by your instructor.
+   2. In the Documentation worksheet, enter your name and the date.
+   3. Go to the Equipment worksheet, scroll up to row 4, and then review the equipment table, which Sally named EquipTbl. See Figure B-1.

# Figure B-1 EquipTbl table in the Equipment worksheet

| ID | Description | Date Acquired | Life | End of Use | Garage | Status | Times Serviced | Max Service | Value |
|---|---|---|---|---|---|---|---|---|---|
| 2160 | Snow Blade | 1/1/2000 | 15 | 1/1/2015 | Field | O | 15 | | $2,099 |
| 2200 | Snow Blade | 1/5/2005 | 15 | 1/1/2020 | Field | O | 10 | | $3,250 |
| 2354 | Crew Truck | 6/30/2005 | 10 | 6/28/2015 | Field | O | 12 | | $32,000 |
| 2364 | Trailer | 8/30/2005 | 10 | 8/7/8/2015 | Field | O | 15 | | $2,225 |
| 2384 | Riding Mower | 2/1/2008 | 5 | 1/30/2013 | Field | O | 8 | Yes | $7,800 |
| 2400 | Crew Truck | 12/16/2008 | 10 | 12/14/2018 | Oak | A | 10 | | $25,000 |
| 2422 | Trailer | 1/2/2010 | 10 | 12/31/2019 | Oak | A | 5 | | $1,800 |
| 2430 | Trailer | 1/6/2010 | 10 | 1/4/2020 | Broad | A | 8 | Yes | $2,125 |
| 2431 | Riding Mower | 1/1/2010 | 5 | 1/1/2015 | Field | O | 8 | Yes | $5,990 |
| 2457 | Riding Mower | 1/19/2010 | 5 | 1/8/2015 | Field | O | 6 | | $8,299 |
| 2458 | Riding Mower | 3/5/2010 | 5 | 3/4/2015 | Oak | O | 7 | | $8,099 |
| 2492 | Snow Blower | 4/1/2010 | 5 | 3/31/2015 | Field | O | 8 | Yes | $1,000 |
| 2550 | Riding Mower | 4/4/2010 | 5 | 4/3/2015 | Oak | O | 7 | | $8,150 |
| 2563 | Trailer | 6/1/2010 | 10 | 5/29/2020 | Field | A | 6 | | $1,950 |
| 2584 | Crew Truck | 10/15/2010 | 10 | 10/12/2020 | Field | A | 7 | | $27,000 |