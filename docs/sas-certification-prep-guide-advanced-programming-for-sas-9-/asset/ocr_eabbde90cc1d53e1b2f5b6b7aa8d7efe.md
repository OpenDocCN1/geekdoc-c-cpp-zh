# # Chapter 21: Controlling Data Storage Space

1. Which of the following statements about uncompressed SAS data files is true?

+   a. The descriptor portion is stored on whatever page has enough room for it.
+   b. New observations are always added in the first sufficient available space.
+   c. Deleted observation space is tracked.
+   d. New observations are always added at the end of the data set.

Correct answer: d

The descriptor portion of an uncompressed data file is always stored at the end of the first data set page. New observations are always added to the end of the data set, and deleted observation space is neither tracked nor reused.

2. Which of the following statements about compressed SAS data files is true?

+   a. The descriptor portion is stored on whatever data set page has enough room for it.
+   b. Deleted observation spaced can be reused.
+   c. Compressed SAS data files have a smaller overhead than uncompressed SAS data files.
+   d. In a compressed SAS data set, each observation must be the same size.

Correct answer: b

The descriptor portion of a compressed data file is always stored at the end of the first data set page. If you specify REUSE=YES, SAS tracks and reuses deleted observation space within a compressed data file. Therefore, every observation in a compressed data file can be a different size. Compressed data files do have a larger overhead than uncompressed data files.

3. Which of the following programs correctly creates reduced-length numeric variables?

```
```sas
data temp;
   infile file1;
   input x 4.
        y 3.
        z 2.;
run;
```
```

```
```sas
data temp;
   format x 4.
        y 3.
        z 2.;
   infile file1;
   input x 4.
        y 3.
        z 2.;
run;
```
```