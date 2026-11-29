# 5.4 Creating Text Output

The **LISTING** destination creates simple text output. Text output consists of basic characters without the special formatting added by applications such as word processors or spreadsheets. Text output has some advantages. It is highly portable, compact when printed, and can be easily edited. **LISTING** is the default destination when you run SAS in batch or in the z/OS operating environment. If you want to produce **LISTING** output in the SAS windowing environment in Microsoft Windows or UNIX, then you must open the **LISTING** destination. There are two ways to do this, either by submitting an ODS **LISTING** statement or via the Tools menu.

**Tools menu**  In the SAS windowing environment, you can open the **LISTING** destination by selecting **Tools ► Options ► Preferences** from the menu bar. Then click the **Results** tab and check the box next to **Create Listing**. SAS will continue to send output to the **LISTING** destination until you close it.

![](bbox=[0.44, 0.32, 0.88, 0.57])

**ODS statement**  You can also open the **LISTING** destination by submitting an ODS **LISTING** statement. The general form of this statement is

```
ODS LISTING;
```

If you submit this statement, then your output will be displayed in the Output window. If you add a **FILE**= option, then the output will be saved in a file instead, and will not appear in the Output window. The following statement tells SAS to send the output to the **LISTING** destination and save the results in a file named AnnualReport.lst.

```
ODS LISTING FILE = 'AnnualReport.lst';
```

Unlike most ODS destinations, you do not need to close the **LISTING** destination in order to see your output. The only reason to close the **LISTING** destination is if you want to stop producing text output. Here is the ODS statement which closes the **LISTING** destination.

```
ODS LISTING CLOSE;
```

**Removing procedure titles**  Some procedures (such as PROC MEANS and PROC FREQ) include the name of the procedure in your output. You can remove procedure names by using the ODS NOPROCTITLE statement. This statement works for all destinations, not just **LISTING**.

```
ODS NOPROCTITLE;
```