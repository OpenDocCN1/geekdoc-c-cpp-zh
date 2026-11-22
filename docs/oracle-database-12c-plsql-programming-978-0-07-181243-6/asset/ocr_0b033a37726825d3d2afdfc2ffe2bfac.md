# Supporting Scripts

This section describes programs placed on the McGraw-Hill Professional website to support the book.

# The LONG to CLOB Script

The expanding_view.sql program contains the stored function to convert a LONG column from a view to a CLOB variable.

# Manage LOBs from the File System

The load_blob_from_file.sql and load_clob_from_file.sql programs show you how to load large objects from the file system.

# Manage CLOB and BLOB LOBs Through the Web

The following SQL, HTML, and PHP files work collectively to show you how to load CLOB and BLOB data types through web applications.

+   - create_web_clob_loading.sql
+   - create_web_blob_loading.sql
+   - UploadItemBlobForm.htm
+   - UploadItemDescriptionForm.htm
+   - ConvertBlobToImage.php
+   - UploadItemBlob.php
+   - UploadItemDescription.php

# Manage BFILE LOBs Through the Web

The following SQL and PHP files work collectively to show you how to load BFILE data types through web applications. The SQL files require you to run them under different ownership and with different privileges.

+   - get_bfilename.sql
+   - get_canonical_bfilename.sql
+   - get_directory_path.sql
+   - ConvertFileToImage.php
+   - QueryRelativeBFILE.php
+   - ReadCanonicalFileToImage.php

# Summary

This chapter has covered how PL/SQL works with BLOB, CLOB, and NCLOB internally stored large objects, and how to define these base types as SecureFiles. You have also seen how to use and leverage internal locators to external BFILE files. Image retrieval has been demonstrated by using the PHP programming language.