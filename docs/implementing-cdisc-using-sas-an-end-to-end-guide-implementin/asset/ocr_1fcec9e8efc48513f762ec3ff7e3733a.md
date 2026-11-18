When the registerstandard.sas program is run, the XYZ123 standard becomes available for use by the SAS Clinical Standards Toolkit.

+   1. This step initializes the toolkit environment.
+   2. This step sets the &_cstGroot macro variable used in step 3.
+   3. This step calls the %cst_registerStandard toolkit SAS macro that puts all of the XYZ123 standard metadata into the toolkit.

Now that the XYZ123 standard has been defined, this custom SDTM standard is available for use in Base SAS in order to convert the source data to SDTM datasets. In Chapter 3, you used Excel to store your study metadata, but here you will use the metadata in SAS Clinical Standards Toolkit. Also, the work that you have done here will be leveraged in Chapter 5 when you use your custom XYZ123 SDTM standard defined in the SAS Clinical Standards Toolkit to create SDTM domains in SAS Clinical Data Integration.

# Building SDTM Datasets

Now that you have your metadata stored in the SAS Clinical Standards Toolkit, you can build the SDTM domains in Base SAS. In this part of the chapter, we look at changing how you wrote SDTM conversion programs in Chapter 3 so that they can leverage the metadata in the SAS Clinical Standards Toolkit. Except for a few changes, the Base SAS programming is almost entirely the same, so we will dissect only the programming in Chapter 3 that creates the DM/SUPPPDM domain.

# Base SAS Macros and Tools for SDTM Conversions

In Chapter 3, we introduced the --DTC SDTM date creation macro %make_dtc_date, the --DY SDTM study day macro %make_sdm_dy, and the codelist format catalog file. For the SAS Clinical Standards Toolkit implementation, you can use those macros and that format catalog exactly as they appeared in Chapter 3. However, you use replacements enabled by the SAS Clinical Standards Toolkit for the %make_empty_dataset macro and the domain-sorting macro %make_sort_order.

# Empty Dataset Creator via the SAS Clinical Standards Toolkit

The SAS Clinical Standards Toolkit comes with a SAS macro that creates an empty dataset for you. This dataset is called %cst_createTablesForDataStandard. To create zero record versions of the SDTM datasets defined in the XYZ123 standard, you would run SAS code that looks like this:

```
* initialize the toolkit framework; ①
%cst_setStandardProperties(
     _cstStandard=CST-FRAMEWORK,
     _cstSubType=initialize);
* define _cstGroot macro variable; ②
%cstutil_setcstgroot;
%cst_createTablesForDataStandard(
```