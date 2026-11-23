removeName for removing a name. addName and removeName should receive string parameters for the first and last names that are to be added or removed from the list. Add a destructor that frees up the memory allocated to the dynamic array. Also, add a copy constructor and overload the assignment operator so that the dynamic array is properly copied from the object on the right-hand side of the assignment to the object on the left-hand side.

# 12. To combat election fraud, your city is instituting a new voting procedure. The ballot has a letter associated with every selection a voter may make. A sample ballot is shown.

+   1. VOTE FOR MAYOR
+      A. Pincher, Penny
+      B. Dover, Skip
+      C. Perman, Sue
+   
+   2. PROPOSITION 17
+      D. YES
+      E. NO
+   
+   3. MEASURE 1
+      F. YES
+      G. NO
+   
+   4. MEASURE 2
+      H. YES
+      I. NO

After submitting the ballot, every voter receives a receipt that has a unique ID number and a record of the voting selections. For example, a voter who submits a ballot for Sue Perman, Yes on Proposition 17, No on Measure 1, and Yes on Measure 2 might receive a receipt with ID 4925 : CDGH

The next day the city posts all votes on its Web page sorted by ID number. This allows a voter to confirm their submission and allows anyone to count the vote totals for themselves. A sample list for the sample ballot is shown.

| ID | VOTES |
|---|---|
| 4925 | CDGH |
| 4926 | AEGH |
| 4927 | CDGI |
| 4928 | BEGI |
| 4929 | ADFH |