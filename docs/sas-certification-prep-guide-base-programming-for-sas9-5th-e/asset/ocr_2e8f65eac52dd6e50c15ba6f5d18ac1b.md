| Num | VarA | VarB |
| --- | --- | --- |
| 2 | A1 | B1 |
| 4 | A2 | B2 |

# Example: Using One-to-One Reading to Combine Data Sets

In the following example, you have basic patient data in Cert.Patients that you want to combine with other patient data that is stored in Cert.Measure. The height and weight data is stored in the data set Cert.Measure. Both data sets are sorted by the variable ID. Notice that Cert.Patients contains eleven observations in which the patient age is less than 60, and Cert.Measure contains six observations.

Figure 10.2 Example: One-to-One Reading

| | ID | Sex | Age |
|---|---|---|---|
| 1 | 1129 | F | 48 |
| 2 | 1387 | F | 57 |
| 3 | 2304 | F | 16 |
| 4 | 2498 | F | 63 |
| 5 | 4759 | F | 60 |
| 6 | 5438 | F | 42 |
| 7 | 6488 | F | 59 |
| 8 | 9012 | F | 39 |
| 9 | 9125 | F | 56 |
| 10 | 8045 | M | 40 |
| 11 | 8125 | M | 39 |

| | ID | Height | Weight |
|---|---|---|---|
| 1 | 1129 | 61 | 137 |
| 2 | 1387 | 64 | 142 |
| 3 | 2304 | 61 | 102 |
| 4 | 5438 | 62 | 168 |
| 5 | 6488 | 64 | 154 |
| 6 | 9012 | 63 | 157 |

To subset observations from the first data set and combine them with observations from the second data set, you can submit the following program:

```
data work.one2one;
   set cert.patients;
   if age<60;
   set cert.measure;
run;
```

The resulting data set, Work.One2one, contains six observations (the number of observations read from the smallest data set, which is Cert.Measure). The last observation in Cert.Patients is not written to the data set because the second SET statement reaches an end-of-file, which stops the DATA step processing.

Figure 10.3 The Resulting Data Set for One-to-One Reading Example

| | ID | Sex | Age | Height | Weight |
|---|---|---|---|---|---|
| 1 | 1129 | F | 48 | 61 | 137 |
| 2 | 1387 | F | 57 | 64 | 142 |
| 3 | 2304 | F | 16 | 61 | 102 |
| 4 | 5438 | F | 42 | 62 | 168 |
| 5 | 6488 | F | 59 | 64 | 154 |
| 6 | 9012 | F | 39 | 63 | 157 |