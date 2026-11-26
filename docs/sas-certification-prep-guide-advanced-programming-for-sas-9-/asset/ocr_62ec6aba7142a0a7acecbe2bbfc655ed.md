# Example

Suppose you have formats stored in the Rpt library and in the Prod.Newfmt catalog. The following OPTIONS statement tells SAS where to find your formats:

```
options fmtsearch=(rpt prod.newfmt);
```

Because no catalog is specified with the Rpt libref, the default catalog name Formats is assumed. This OPTIONS statement creates the following search order:

![](bbox=[0.2, 0.235, 0.51, 0.425])

Because the Work and Library librefs were not specified in the FMTSEARCH= option, they are searched in default order.

# Substituting Formats to Avoid Errors

Consider what happens if you forget to specify a catalog in the FMTSEARCH= option, misspell a format name, or make some other mistake that causes SAS to fail to locate the format you have specified.

By default, the FMTERR system option is in effect. If you use a format that SAS cannot load, SAS issues an error message and stops processing the step. To prevent this, you must change the system option FMTERR to NOFMTERR. When NOFMTERR is in effect, SAS substitutes a format for the missing format and continues processing.

General form, FMTERR system option:

```
OPTIONS FMTERR | NOFMTERR;
```

where

+   FMTERR
+   specifies that when SAS cannot find a specified variable format, it generates an error message and stops processing. Substitution does not occur.

+   NOFMTERR
+   replaces missing formats with the w. or $w. default format and continues processing.

# Example

Suppose the FMTERR system option is in effect. In a previous example, we created the $ROUTES. format to group airline routes into zones. In the following code, the $ROUTES. format is misspelled: