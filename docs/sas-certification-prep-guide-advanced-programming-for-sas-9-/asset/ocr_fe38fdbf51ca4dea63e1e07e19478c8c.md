# Managing Indexes with PROC DATASETS and PROC SQL

You can use the INDEX CREATE statement or the INDEX DELETE statement in PROC DATASETS to create an index on or delete an index from an existing data set. Using PROC DATASETS to manage indexes uses less system resources than it would to rebuild the data set and update indexes in the DATA step. If you want to delete an index and create an index in the same PROC DATASETS step, you should delete the old index before you create the new index so that SAS can reuse space from the deleted index. You can also use PROC SQL to create an index on or delete an index from an existing data set.

# Documenting and Maintaining Indexes

All indexes that are created for a particular data set are stored in one file in the same SAS library as the data set. You can use PROC CONTENTS to print a list of all indexes that exist for a data set, along with other information about the data set. The CONTENTS statement of the PROC DATASETS step can generate the same list of indexes and other information about a data set.

Many of the maintenance tasks that you perform on your data sets will affect the index file that is associated with the data set. When you copy a data set with the COPY statement in PROC DATASETS, the index file is reconstructed for you. When you rename a data set or rename a variable with PROC DATASETS, the index file is automatically updated to reflect this change.

# Syntax

```
DATA SAS-data-set-name;
   point-variable=CEIL(RANUNI(seed) *nobs-variable);
   SET SAS-data-set-name POINT=point-variable NOBS=nobs-variable;
   STOP;
RUN;
OPTIONS MSGLEVEL=N | I;
DATA SAS-data-file-name (INDEX=
   (index-specification-1</UNIQUE><...index-specification-n</UNIQUE>>));
   SET SAS-data-set-name;
RUN;
RUN;
PROC DATASETS LIBRARY=libref <NOLIST>;
   MODIFY SAS-data-set-name;
   INDEX DELETE index-name;
   INDEX CREATE index-specification;
QUIT;
PROC SQL;
   CREATE <UNIQUE> INDEX index-name
      ON table-name(column-name-1<...,column-name-n>);
   DROP INDEX index-name FROM table-name;
QUIT;
PROC CONTENTS DATA=<libref>SAS-data-set-name;
RUN;
PROC DATASETS <LIBRARY=libref> <NOLIST>;
   CONTENTS DATA=<libref>SAS-data-set-name;
```