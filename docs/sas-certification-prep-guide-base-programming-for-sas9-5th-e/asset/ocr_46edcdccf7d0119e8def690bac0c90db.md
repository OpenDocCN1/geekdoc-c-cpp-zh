TIP You can delete formats using PROC CATALOG.

# Assigning Formats to Variables

Just as with SAS formats, you associate a user-defined format with a variable in a FORMAT statement.

```
data work.carsurvey;
set cert.cars;
format Sex gender. Age agegroup. Color $col. Income Dollar8.;
run;
```

Remember, you can place the FORMAT statement in either a DATA step or a PROC step. By placing the FORMAT statement in a DATA step, you permanently associate a format with a variable. Note that you do not have to specify a width value when using a user-defined format.

When you submit the PRINT procedure, the output for Work.CarSurvey now shows descriptive labels instead of the values for Age, Sex, Income, and Color.

```
proc print data=work.carsurvey;
run;
```

# Output 12.1 Work.CarSurvey Data Set with Formatted Values

| Obs | Age | Sex | Income | Color |
|---|---|---|---|---|
| 1 | Teen | Male | $14,000 | Sunburst Yellow |
| 2 | Adult | Male | $65,000 | Rain Cloud Gray |
| 3 | Adult | Female | $35,000 | Moon White |
| 4 | Adult | Male | $44,000 | Sunburst Yellow |
| 5 | Adult | Female | $83,000 | Moon White |
| 6 | Senior | Male | $44,000 | Sky Blue |
| 7 | Teen | Female | $15,000 | Rain Cloud Gray |
| 8 | Senior | Female | $33,000 | Sky Blue |

When associating a format with a variable, remember to do the following:

+   - Use the same format name in the FORMAT statement that you specified in the VALUE statement.
+   - Place a period at the end of the format name when it is used in the FORMAT statement.

If you do not format all of a variable's values, then those that are not listed in the VALUE statement are printed as they appear in the SAS data set. In the example below, the value of 2 was not defined in the VALUE statement for GENDER as shown in observation 3, 5, 7, and 8.

```
libname formlib 'C:\Users\Student1\formats\lib';
proc format lib=formlib;
value gender
    1 = 'Male';
value agegroup
    13 <= 20 = 'Teen'
    20 <= 65 = 'Adult'
```