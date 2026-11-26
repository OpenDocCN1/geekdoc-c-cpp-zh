+   a. Work.Formats ⇔ Abc.Newfmt ⇔ Sasuser.Formats ⇔ Library.Formats
+   b. Work.Formats ⇔ Library.Formats ⇔ Abc.Newfmt ⇔ Sasuser.Formats
+   c. Work.Formats ⇔ Abc.Newfmt ⇔ Sasuser.Format
+   d. the default search order

Correct answer: b

SAS will search in the order specified on the FMTSEARCH= option. By default, SAS searches in the Work and Library libraries first unless they are specified on the option. Because Library is not specified here, it is searched after Work.

+   8. What option is used with PROC FORMAT to document the formats in a particular format catalog?
+   a. FMTSEARCH
+   b. FMTERR
+   c. CATALOG
+   d. FMTLIB

Correct answer: d

The FMTLIB keyword is used to document the formats in a catalog. You can use the SELECT and EXCLUDE statements to process specific formats rather than the entire catalog.

+   9. Which set of statements would you add to the PROC CATALOG code to copy the LEVELS. and SPICKS. formats from the Sasuser.Formats catalog to the Work.Formats catalog?
+   proc catalog cat=sasuser.formats;
+   ?
+   ?
+   run;
+   a. copy out=sasuser.formats;
+      select levels.format spicks.format;
+   b. copy out=work.formats;
+      select levels.spicks;
+   c. copy out=work.formats;
+      select levels.format picks.formatc;
+   d. copy out=work.formats;
+      select levels.format spicks.format;

Correct answer: c

In the COPY statement, OUT= specifies the catalog to which you want to copy the format catalog entry. In the SELECT statement you specify the catalog entries by their entire name. Remember that numeric formats are stored with the extension .FORMAT and character formats are stored with the extension .FORMATC.

+   10. Given the following PROC FORMAT step, how is the value 6.1 displayed when the SKICOND format is applied?