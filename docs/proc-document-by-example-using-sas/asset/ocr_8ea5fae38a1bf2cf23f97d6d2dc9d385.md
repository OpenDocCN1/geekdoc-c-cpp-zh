suitability for your purpose. The reports that you run might be voluminous; you might need to save them and answer questions in a hurry if somebody asks. If they do, you might not have the time to rerun the analysis that created the reports. The DOCUMENT procedure is perfect for such as task. Program 6.3 shows one such folder. You might have other ways that you envision structuring your folders to best access your output. The backslash in the code is a line continuation. It is not intended to be part of the label.

# Program 6.3: Making a Subfolder in the Path Below

```
proc document name=new(write);
   make dataquality;
   setlabel dataquality 'Basic reports to assess a new data set \
      such as Freqs, Missing Values, Means';
   make dataquality histograms;
   make dataquality character_vars;
   list / details levels=3;
   run;
   quit;
```

The resulting document is shown in Output 6.1. In order to fit the output to the page, some columns were omitted. If you would like to see how this was done, see Chapter 11, “Working with Templates.”

# Output 6.1: An Empty Document with More Than One Level of Folders

![](bbox=[0.04, 0.39, 0.94, 0.62])

With the folders in place, you might be wondering how to store output in your new folders. There are several ways. After sending code to the ODS DOCUMENT destination, you can use the MOVE TO statement to customize the order of your output. This is demonstrated in Program 6.13 through use of the COPY TO and MOVE TO statements.

It is helpful in some applications to set up your folder structure before starting work. For example, a pharmaceutical company might organize product development work into folders as shown in Program 6.4.

# Program 6.4: Setting Up a Document Before Starting Work

```
proc document name=mylib.drugs;
   make new_cardiac_drug;
   make cardiac_drug\marketing_surveys;
   make cardiac_drug\clinical_trials;
   make cardiac_drug\clinical_trials\pt_recruitment;
   make new_cholesterol_drug;
   /* etc */
   run;
```

When it is time to populate the document with procedure output, use the DIR= option in the ODS