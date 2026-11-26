# Defining a Unique Format

# The VALUE Statement

Use the VALUE statement to define a format for displaying one or more values.

```
Syntax, VALUE statement:
VALUE, format-name
   range1='label1'
   range2='label2'
   ...more-format-names...;;
```

The following are true about format-name:

+   • A format name must begin with a dollar sign ($) if the format applies to character data.
+   • A format name must be a valid SAS name.
+   • A format name cannot be the name of an existing SAS format.
+   • A format name cannot end in a number.
+   • A format name does not end in a period when specified in a VALUE statement.
+   • A numeric format name can be up to 32 characters long.
+   • A character format name can be up to 31 characters long.

Tip: If you are running a version of SAS prior to SAS9.9, the format name must be a SAS name up to eight characters long and cannot end in a number.

Notice that the statement begins with the keyword VALUE and ends with a semicolon after all the labels have been defined. The following VALUE statements create the GENDER, AGEGROUP, and SCOL formats to specify descriptive labels that are later assigned to the variables Sex, Age, and Color respectively:

```
proc format;
   value gender
      1 = 'Male'
      2 = 'Female';
   value agegroup
      13 -< 20 = 'Teen'
      20 -< 65 = 'Adult'
      65 - HIGH = 'Senior';
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

The VALUE range specifies the following types of values:

+   • a single value, such as 24 or 's'
+   • a range of numeric values, such as 0-1500
+   • a range of character values enclosed in quotation marks, such as 'A'-'M'