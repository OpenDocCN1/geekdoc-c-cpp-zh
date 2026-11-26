# Table 2.1 Environments and SAS Libraries

| Environment | Library Definition |
|---|---|
| Windows, UNIX | a group of SAS files that are stored in the same directory. Other files can be stored in the directory, but only the files that have SAS file extensions are recognized as part of the SAS library. |
| z/OS | a specially formatted host data set in which only SAS files are stored. |

# Storing Files Temporarily or Permanently

Depending on the library name that you use when you create a file, you can store SAS files temporarily or permanently.

# Table 2.2 Temporary and Permanent SAS Libraries

| | |
|---|---|
| Temporary SAS libraries last only for the current SAS session. | If you do not specify a library name when you create a file, the file is stored in the temporary SAS library, Work. If you specify the library name Work, then the file is stored in the temporary SAS library. When you end the session, the temporary library and all of its files are deleted. |
| Permanent SAS libraries are available to you during subsequent SAS sessions. | To store files permanently in a SAS library, specify a library name other than the default library name Work. In the example, when you specify the library name Cert when you create a file, you are specifying that the file is to be stored in a permanent SAS library. |

# Referencing SAS Files

# Referencing Permanent SAS Data Sets

To reference a permanent SAS data set in your SAS programs, use a two-level name consisting of the library name and the data set name:

```
libref.dataset
```

In the two-level name, libref is the name of the SAS library that contains the data set, and data set is the name of the SAS data set. A period separates the libref and data set name.