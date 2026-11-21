6. Save the project and then execute it. When the Form appears, click the Button to view records. You see the data for the first record you entered when you run the EnterInvoices application; your Form should look like the one in Figure 14-33. Click the Button again to display the next record.

![](bbox=[0.36, 0.185, 0.74, 0.465])

Figure 14-33 Typical execution of ViewInvoices program

7. Continue to click the Button to view each record. After you view the last record you entered, click the Button again. An unhandled exception is generated, as shown in Figure 14-34, because you attempted to read data past the end of the input file.

![](bbox=[0.37, 0.625, 0.9, 0.77])

Figure 14-34 Error message window displayed after user attempts to read past the end of the file

8. Click the Details button in the UnhandledException window to view details of the error. Figure 14-35 shows that a System.NullReferenceException was thrown and not handled.