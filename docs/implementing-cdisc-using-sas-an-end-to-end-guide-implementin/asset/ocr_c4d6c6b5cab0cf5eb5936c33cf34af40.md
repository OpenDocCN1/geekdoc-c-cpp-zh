```
_cstStandard=XYZ std CDISC-SDTM,
_cstStandardVersion=3.1.2,
_cstOutputLibrary=work();
```

+   1. This step initializes the toolkit environment.
+   2. This step sets the &cstgroot macro variable used in step 3.
+   3. This step calls the %cst_createTablesForDataStandard macro, creates an empty SAS dataset for every domain dataset found in the XYZ123 standard, and stores those datasets in the SAS WORK library.

# Domain Sorter via the SAS Clinical Standards Toolkit

In Chapter 3, there is a SAS macro that sorts the data based on the metadata found in Excel. Here, we modify that macro to sort the data based on the SAS Clinical Standards Toolkit XYZ123 metadata.

```
* make_sort_order.sas creates a global macro variable called *;
* **SORTSTRING where ** is the name of the dataset that contains *;
* the metadata specified sort order for a given dataset. *;
*
* MACRO PARAMETERS:
* dataset = the dataset or domain name
*;
*--------------------------------------------------------------------*;
%macro make_sort_order(dataset=);
** create **SORTSTRING macro variable;
%global &dataset._SORTSTRING;
data null;
set %cst_getToolkitGlobalLibrary()
metadata(reference_tables.sas7bdat);
where upcase(table) = "&dataset";
call symputx(compress("&dataset" || "SORTSTRING"),
left (keys));
run;
%mend make_sort_order;
```

When the %make_sort_order macro is executed, the **SORTSTRING global macro variable is created.

+   1. Here you use the reference tables.sas7bdat SAS Clinical Standards Toolkit XYZ123 SDTM domain metadata dataset as the source metadata instead of Excel.
+   2. The **SORTSTRING variable is created in this step, which is used in the final dataset sorting when the actual domain is created. The KEYS variable comes from the reference_tables.sas7bdat dataset. In this case, we are assuming that you want your final domain sorted by the KEYS variables as defined in the study metadata.