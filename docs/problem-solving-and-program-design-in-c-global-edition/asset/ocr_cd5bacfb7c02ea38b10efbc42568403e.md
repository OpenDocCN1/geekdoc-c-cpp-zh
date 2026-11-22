Concorde
2140
25.61 62.2 C
supersonic airliner

4. A sparse matrix is a two-dimensional array in which a large number of the elements are zero. A concise text file representation of a sparse matrix needs to store only the array dimensions on the first line and the number of nonzero elements on the second. Each of the remaining lines should contain three numbers—row subscript, column subscript, and value of one nonzero entry. Write a program that converts a text file containing a traditional matrix representation to a text file containing a compressed sparse matrix. The program should open the file containing the traditional representation (a line with dimensions followed by matrix contents a row at a time), call a function scan_matrix to input the matrix, open the output file, and call a function write_sparse to store the compressed representation. Write a second program that reverses the process—doing input of a sparse matrix file and creating a file containing the traditional representation. For the second program, write functions scan_sparse and write_matrix.

5. Write a program that reads the data from a text file and prints all the uppercase letters present in it into another text file. The program must generate an error message if necessary. Modify the same program to read a text file and print all the lines that start with letter “A” instead. This program too must generate an error message if necessary. (Hint: You may have to first create a file and then pass its name in fopen function.)

6. Write a program that helps the user to consider a range of interest rates for a mortgage over 20, 25, and 30 years. Prompt the user to enter the amount of the loan and a minimum and maximum interest rate (in whole percentages). Then write a text file containing a table of the form,

| Interest Rate | Loan Amount: $50,000.00 Duration (years) | Monthly Payment | Total Payment |
|---|---|---|---|
| 10.00 | 20 | | |
| 10.00 | 25 | | |
| 10.00 | 30 | | |
| 10.25 | 20 | | |
| . | | | |
| . | | | |
| . | | | |

The output file should contain payment information on a particular loan amount for interest rates from the minimum rate to the maximum rate in increments of 0.25%. The loan durations should be 20, 25, and 30 years. Output the monthly payment and total payment values rounded to two decimal