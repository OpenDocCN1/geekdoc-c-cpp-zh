```
```php
$out .= '<div>';
$out .= '<div style="margin-right:5px;float:left;">';
$out .= '<img src="' . $photo . '">';;
$out .= '</div>';
$out .= '<div style="position-relative;">'. $data . '</div>';
$out .= '</div>';
$out .= '</td><tr>';
$out .= '</table>';
// Print the HTML table.
print $out;
// Disconnect from database.
oci_close($c1);
echo
// Assign the OCI error and format double and single quotes.
$errorMessage = oci_error();
print htmlentities($errorMessage['message'])."<br />";
?>
```
```

While QueryRelativeBFILE.php works for web-based solutions, it fails to work for server-side programs that require the canonical filename, which is always an absolute value. It is less expensive in terms of machine resources because it only reads the image file and serves it to the Apache server. The problems with this approach are twofold. First, you have an administrative duty to synchronize the two virtual directories. Second, any user can view the source and determine some information about your physical file structure. As a security precaution, consuming a small amount of overhead to obfuscate (hide) the location of files is a good thing. Likewise, eliminating the job of synchronizing Apache and Oracle Database 12c virtual directories makes your application less expensive to maintain. Figure 10-6 shows the output of this relative image query.

This section has shown you how to configure and use virtual directories to support external BFILE locators. It has also compared the process of using Apache alias and virtual directories to the process of using the database to resolve external file locations. The next section shows you how to remove the rules, and how to access the canonical path and filenames stored in the database catalog.

# ## Reading Canonical Path Names and Filenames

This section demonstrates how you can modify the database catalog and enable your programs to translate a BFILE locator to secure both the canonical path name and the canonical filename. You must open permissions to secure the virtual directory information owned by the sys user. As a rule of thumb, you should grant access to sys objects with care and allow only the minimum access required when building your database applications. This generally translates to a two-step process. First, you grant the privilege from sys to system. Second, you encapsulate the privilege by writing a stored function or procedure (and don't forget to wrap the source from prying eyes, too).

The data required for capturing canonical paths is found in the dba_directories view. The system user for a CDB or the ADMIN user for a PDB only has privileges through the SELECT_CATALOG_ROLE role, which limits the system user access to only viewing the dba_directories view. Role privileges disallow a user to build a stored function or procedure that queries the catalog view. Hence, the system user can't accesses the dba_directories view through only a SELECT_CATALOG_ROLE role.