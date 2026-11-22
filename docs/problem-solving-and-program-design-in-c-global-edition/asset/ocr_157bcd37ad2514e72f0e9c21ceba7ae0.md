```
FILE *nums_txt_inp, *psn_txt_inp, *psn_txt_output;
/* text files */

nums_inp = fopen("nums.bin", "rb");
nums_txt_inp = fopen("nums.txt", "r");
psn_inp = fopen("persons.bin", "rb");
psn_txt_inp = fopen("persons.txt", "r");
psn_txt_out = fopen("persout.txt", "w");
psn_output = fopen("persout.bin", "wb");
nums_out = fopen("numsout.bin", "wb");
```

+   a. fread(________, sizeof(person_t), 1,
+   b. fscanf(psn_txt, ______, " %s", ______);
+   c. fwrite(&secc, ______, 1, psn______);
+   d. fwrite(num_err______, ______, ______,
+   e. fread(&num_err[3], ______, ______,
+      nums_inp);
+   f. fprintf(psn_txt_output, " %s %d \f\n", ______,
+      ______);

# Programming

+   1. Write a function `fread_units` that is similar to the `load_units` function from the Universal Measurement Conversion Program (see Fig. 10.12) except it assumes that the unit conversion data have been stored as a binary file. The function should ask the user for the name of a binary file, open the file, and get up to `unit_max` type `unit_t` values to place in array `units`. Be sure to send back to the calling function the size of the used portion of the array.

# 11.3 Searching a Database

Computerized matching of data against a file of records is a common practice. For example, many real estate companies maintain a large file of property listings. A realtor can process the file to locate desirable properties for a client. Similarly, mail-order firms purchase large files of information on potential customers. These large files of data are called **databases**. In this section, we will write a program that searches a database to find all records that match a proposed set of requirements.

**database** a vast electronic file of information that can be quickly searched by subject headings or keywords