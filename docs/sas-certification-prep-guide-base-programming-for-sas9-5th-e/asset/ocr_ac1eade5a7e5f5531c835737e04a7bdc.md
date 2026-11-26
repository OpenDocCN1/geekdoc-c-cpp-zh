# Figure 16.9 ODS PDF Output with the FestivalPrinter Style Applied

![](bbox=[0.12, 0.105, 0.84, 0.395])

# Creating RTF Output with ODS

# The ODS RTF Statement

To open, manage, or close the RTF destinations that produces output that is written in Rich Text Format for use with Microsoft Word, use the ODS RTF statement:

Syntax, ODS RTF statement:

```
ODS RTF <(ID=)identifier> <action>;
```

+   <ID=identifier> enables you to open multiple instances of the same destination at the same time. Each instance can have different options.

+   identifier can be numeric or can be a series of characters that begin with a letter or an underscore. Subsequent characters can include letters, underscores, and numerals.

+   action can be one of the following:

+   CLOSE action closes the destination and any files that are associated with it.

+   EXCLUDE exclusions| ALL | NONE action excludes one or more output objects from the destination.

Note: The default is NONE. A destination must be open for this action to take effect.

+   SELECT selections| ALL | NONE action selects output objects for the specified destination.

Note: The default is ALL. A destination must be open for this action to take effect.

+   SHOW action writes the current selection list or exclusion list for the destination to the SAS log.

Note: If the selection or exclusion list is the default list (SELECT ALL), then SHOW also writes the entire selection or exclusion list. The destination must be open for this action to take effect.