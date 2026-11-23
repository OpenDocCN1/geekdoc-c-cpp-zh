# Positioning Arguments

The statements to move document folders and objects require not only a destination path, but also a position within the path. With the DOCUMENT procedure, you are arranging output for replay, and replaying requires a specific order. You must keep your desired replay order in mind as you manage your output. Therefore, you must specify the order, or accept the default. You do that by inserting at the end of the destination folder the results of the statements covered in this chapter.

The following statements require a positioning argument. Statements in italics are covered in later chapters.

```
COPY TO
MOVE TO
LINK TO
IMPORT TO
```

The following positioning arguments are available:

```
BEFORE=path
AFTER=path
FIRST
LAST
```

There might be more than one way to specify a position. If the folder is empty, FIRST and LAST are the same. Similarly, if you want to put an object in the third position, you can put it after the second or before the third.

The section about file operations provides examples of these positioning arguments. Chapter 8, “Exporting to Data Sets,” and Chapter 10, “Working with Links,” provide additional examples.