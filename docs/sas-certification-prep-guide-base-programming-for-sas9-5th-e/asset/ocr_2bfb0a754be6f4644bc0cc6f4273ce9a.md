# Figure 7.2 Compilation and Execution Phases of DATA Step Processing

Compiles SAS statements (includes syntax checking)

+   Creates
+   * a program data vector (PDV)
+   * descriptor information

# Compilation Phase

# Execution Phase

Begins with a DATA statement (counts iterations).

Sets variable values to missing in the PDV.

Reads and stores observations directly into the PDV.

Writes an observation to the SAS data set, except those marked to be dropped.

Executes subsequent programming statement sequentially and updates the PDV.

End-of-File Marker
Are there anymore records to read?

Returns to the beginning of the SAS DATA step. SAS counts another iteration, reads, and executes.

SAS confirms that the input data file was read and displays the number of observations and variables in the data set.