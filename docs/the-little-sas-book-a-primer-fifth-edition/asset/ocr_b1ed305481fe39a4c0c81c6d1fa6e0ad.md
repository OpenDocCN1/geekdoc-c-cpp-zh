# 2.1 Methods for Getting Your Data into SAS

![](bbox=[0.151, 0.214, 0.235, 0.277])

Data come in many different forms. Your data may be handwritten on a piece of paper, or typed into a raw data file on your computer. Perhaps your data are in a database file on your personal computer, or in a database management system (DBMS) on the mainframe computer at your office. Wherever your data reside, there is a way for SAS to use them. You may need to convert your data from one form to another, or SAS may be able to use your data in their current form. This section outlines several methods for getting your data into SAS. Most of these methods are covered in this book, but a few of the more advanced methods are merely mentioned so that you know they exist. We do not attempt to cover all methods available for getting your data into SAS, as new methods are continually being developed, and creative SAS users can always come up with clever methods that work for their own situations. But there should be at least one method explained in this book that will work for you.

Methods for getting your data into SAS can be put into four general categories:

+   - entering data directly into SAS data sets
+   - creating SAS data sets from raw data files
+   - converting other software’s data files into SAS data sets
+   - reading other software’s data files directly

Naturally, the method you choose will depend on where your data are located, and what software tools are available to you.

**Entering data directly into SAS data sets** Sometimes the best method for getting your data into SAS is to enter the data directly into SAS data sets through your keyboard.

+   - The Viewable window, discussed in section 2.2, is included with Base SAS software. Viewable allows you to enter your data in a tabular format. You can define variables, or columns, and give them attributes such as name, length, and type (character or numeric).
+   - SAS Enterprise Guide software, which is included with Base SAS for Windows, has a data entry window that is very similar to the Viewable window. As with Viewable, you can define variables and give them attributes.
+   - SAS/FSP software allows you to design custom data entry screens. It also has the capability for detecting data entry errors as they happen. The SAS/FSP product is licensed separately from Base SAS software.

**Creating SAS data sets from raw data files** Much of this chapter is devoted to reading raw data files (also referred to as text, ASCII, sequential, or flat files). You can always read a raw data file since the DATA step is an integral part of Base SAS software. And, if your data are not already in a raw data file, chances are you can convert your data into a raw data file. There are two general methods for reading raw data files:

+   - The DATA step is so versatile that it can read almost any type of raw data file. This method is covered in this chapter starting with section 2.4.