| Stored Value | Format | Displayed Value |
| :--- | :--- | :--- |
| 0 | DATE7. | 01JAN60 |
| 0 | DATE9. | 01JAN1960 |

**TIP** If a format is too small, the following message is written to the SAS log:
NOTE: At least one W.D format was too small for the number to be printed. The decimal might be shifted by the 'BEST' format.

# The FORMAT Procedure

# Definitions

SAS format determines how variable values are printed according to the data type: numeric, character, date, time, or timestamp.

SAS informat determines how data values are read and stored according to the data type: numeric, character, date, time, or timestamp.

# A Word about PROC FORMAT

SAS provides you with formats and informats that you can use to read and write your data. However, if the SAS formats or informats do not meet your needs, you can use the FORMAT procedure to define your own formats and informats. PROC FORMAT stores user-defined formats and informats as entries in a SAS catalog.

The following output of Work.Carsurvey has a value of 1 or 2 for Sex, and values of B, G, w, and Y for Color. SAS does not provide formats to make the values for Sex and Color easier to read. You can create your own formats to format the values. You can also apply a format to the values of Income.

Figure 12.5 Work.Carsurvey Data Set

| Obs | Age | Sex | Income | Color |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 19 | 1 | 14000 | Y |
| 2 | 45 | 1 | 65000 | G |
| 3 | 62 | 2 | 35000 | W |
| 4 | 31 | 1 | 44000 | Y |
| 5 | 58 | 2 | 83000 | W |
| 6 | 68 | 1 | 44000 | B |
| 7 | 17 | 2 | 15000 | G |
| 8 | 70 | 2 | 33000 | B |