# # Determining the Directory Where ODS Output Is Stored

ODS stores SAS output in a nested series of folders, based on the path. The point to remember is that every time TRACE outputs something, it is telling you “this is where I plan to store this output in the document.” It is not necessary to use the ODS TRACE statement when you save SAS output to an ODS destination. However, it is quite helpful to do so until you get a sense of how ODS sets the path of an output.

For example, consider from Output 2.1, the ODS output object that has the following pathname:

```
Univariate.Weight.Moments
```

This would be stored in the document at the path:

```
\Univariate#1\Weight#1\Moments#1
```

The numbers after the hash sign (#) are called sequence numbers. Sequence numbers exist to distinguish output that is produced from SAS programs that have been run multiple times. This topic will be covered in more detail in the next chapter.

What remains is to figure out where the folder Univariate will be stored. The location can vary, but if no further information is provided, the default is to store the folders at the top level of the document. Therefore, the moments output would be stored in the document at the following address, or path:

```
\Univariate#1\Weight#1\Moments#1
```