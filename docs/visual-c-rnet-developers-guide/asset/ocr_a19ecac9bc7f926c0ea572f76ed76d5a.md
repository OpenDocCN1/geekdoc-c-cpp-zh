Drawing a line under the headings comes next. Notice that drawing a line is a two-step process. First, you use the **MoveTo()** function to move the pen to a specific point on the page, and then you use the **LineTo()** function to actually draw the line. Think of **MoveTo()** as moving with the pen up and **LineTo()** as moving with the pen down.

The last part of our print routine makes use of the data that's already available in the recordset (m_Pset). All that this code does is move from record to record in the recordset and print its contents to the printer or screen. Notice the use of data conversion routines to convert the data from a native database format to a CString. Also notice that the routines won't add a dollar sign ($) or other currency symbol to your output, so the example adds the "$" manually. How does the printed output of our application look? Figure 8-3 shows an example of what you should see when using the File | Print Preview command in the example application.

![](bbox=[0.196, 0.303, 0.626, 0.543])

Figure 8-3: The print routine provides a tabular report of the content of the example database.