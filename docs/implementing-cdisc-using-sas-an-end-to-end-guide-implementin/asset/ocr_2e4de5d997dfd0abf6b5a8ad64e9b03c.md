# SDTM Metadata

It is our assertion that in order to build SDTM files quickly and accurately it is essential to have good metadata to drive your process. However, for the sake of argument, let us look at just using Base SAS alone to perform the SDTM data conversions. You might write SAS programs that look something like this:

```
data dm;
set sourcedata.demographics;
length usubjid $ 24 race $ 30;
label usubjid = "Unique Subject ID"
race = "Race";
usubjid = put(subject,10.);
if nrace = 1 then
race = "WHITE";
else if nrace = 2 then
race = "BLACK OR AFRICAN AMERICAN";
else if nrace = 3 then
race = "OTHER";
run;
```

+   1. Variable lengths are buried in the SAS code, which makes them hard to change globally and difficult to make consistent across domains.
+   2. Variable labels are buried in the SAS code, which makes them hard to change globally and difficult to make consistent across domains.
+   3. SDTM-controlled terminology is buried in the SAS code, making it hard to verify, maintain, and get into the define.xml file.

If you take this type of Base SAS approach to your SDTM conversion work, then you will run into the following problems because your SDTM metadata is buried in your SAS code:

+   - Your SAS code will be hard to maintain.
+   - Achieving variable attribute consistency across SDTM domains will be difficult. Lengths, labels, and variable types can vary for the same variable across domains.
+   - You will have a very difficult time building a proper define.xml file for your submission. At best, your define.xml file will be based on the data that was observed and will omit possible controlled terminology values not actually observed.

In this chapter, we use Microsoft Excel files to house our SDTM metadata for later use in SAS. You could, and probably should, have your metadata stored in a better tool than Microsoft Excel files, such as a relational database such as Oracle or a tool like SAS Clinical Data Integration (to be discussed in Chapter 5). However, for the purposes of this chapter, we chose the Excel file format because it is readily available to most users and tends to be the common exchange mechanism of business data in lieu of sufficient software. Our goal is to have a central SDTM metadata repository so that you can more easily generate valid SDTM domains and so that you can build a proper define.xml file in the end.