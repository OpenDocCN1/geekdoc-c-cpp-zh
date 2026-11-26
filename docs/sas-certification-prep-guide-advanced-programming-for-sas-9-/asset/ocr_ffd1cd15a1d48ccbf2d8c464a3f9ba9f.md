# Types of Indexes

You can create two types of indexes:

+   • a simple index.

+   • a composite index.

A simple index consists of the values of one key variable, which can be character or numeric. When you create a simple index, SAS assigns the name of the key variableas the name of the index.

A composite index consists of the values of multiple key variables, which can be character, numeric, or a combination. The values of these key variables are concatenated to form a single value. For example, if an index is built on the key variables Lastname and Firstname, a value for the index is composed of the value for Lastname followed by the value for Firstname. When you create a composite index, you must specify a unique index name that is not the name of any existing variable or index in the data set.

Often, only the first variable of a composite index is used. For example, you could use the composite index specified in the example above (Lastname plus Firstname) for a WHERE expression that uses only Lastname. For example, the expression where Lastname='Smith' uses the composite index because Lastname is the first variable in the index. That is, the value for Lastname is the first part of the value listed in the index.

# Creating Indexes in the DATA Step

# Overview

To create an index at the same time that you create a data set, use the INDEX= data set option in the DATA statement.

```
General form, DATA statement with the INDEX= option:
DATA SAS-data-file-name (INDEX=
(index-specification-1</UNIQUE><...index-specification-n>
<UNIQUE>));
```

+   where
+   SAS-data-file-name
+   is a valid SAS data set name.
+   index-specification
+   for a simple index is the name of the key variable.
+   index-specification
+   for a composite index is (index-name=(variable-1...variable-n)).
+   UNIQUE
+   option specifies that values for the key variable must be unique for each observation.

Note: SAS stores the name of a composite index exactly as you specify it in the INDEX= option. Therefore, if you want the name of your index to begin with a