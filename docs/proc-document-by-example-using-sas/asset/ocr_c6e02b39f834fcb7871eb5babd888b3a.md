# Absolute Pathnames

The syntax for an absolute pathname is as follows:

```
\<libname>.>memname>path
```

For example, \MYLIB.FIRSTDOC\univariate#1\ specifies the absolute pathname of the path \univariate#1\ in the MYLIB.FIRSTDOC document. It is necessary to have absolute pathnames when working with statements that handle paths that lie in a document that is not the current document. If both the source and destination paths are in the current document, it is not necessary to use the absolute pathname. Absolute pathnames are also covered in Chapter 8, “Exporting to Data Sets,” when discussing the SASEDOC engine.