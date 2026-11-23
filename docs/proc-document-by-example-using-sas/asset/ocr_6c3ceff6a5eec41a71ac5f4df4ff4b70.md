ODS name as well as on the name of the SAS data set that will hold that output.

The REPLAY statement now uses the / DEST=OUTPUT ② option to direct output to the data OUTPUT destination. The name of the file that is created is in the ODS output statement. The output data set is *not* named output. The OUTPUT destination is waiting offstage for the specific output objects for which it is listening. Strictly speaking, it is not necessary to include this option because the DOCUMENT procedure will send output to all open destinations. In this instance, only the OUTPUT destination is of interest. Thus, when you use the DEST=OUTPUT option, only the OUTPUT destination receives the output.

It is always good practice to close any destination when you are finished writing to it. The OUTPUT destination is no exception. ③

Figure 8.2 differs from Figure 8.1 in that the UNIVARIATE procedure output has been replaced with a REPLAY statement from the DOCUMENT procedure.

Figure 8.2: ODS with the DOCUMENT