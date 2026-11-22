
```php
oci_bind_by_name($s, ':id', $id);
// Execute the PL/SQL statement.
if (oci_execute($s)) {
    // Return a LOB descriptor as the value.
    while (oci_fetch($s)) {
        for ($i = 1; $i <= oci_num_fields($s); $i++) {
            if (is_object(oci_result($s, $i))) {
                if ($size = oci_result($s, $i)->size()) {
                    $data = oci_result($s, $i)->read($size);
                } else {
                    $data = "&nbsp;";
                }
            } else {
                if (oci_field_is_null($s, $i)) {
                    $title = "&nbsp;";
                } else {
                    $title = oci_result($s, $i);
                }
            }
            $title = oci_result($s, $i);
        }
    }
    // Free statement resources.
    oci_free_statement($s);
    // Format HTML table to display BLOB photo and CLOB description.
    $out = '<table border="1" cellpadding="5" cellspacing="0">';
    $out .= '<tr>';
    $out .= '<td align="center" class="e">'.$title.'</td>';
    $out .= '</tr>';
    $out .= '<tr>';
    $out .= '<td class="v">';
    $out .= '<div>';
    $out .= '<div style="margin-right:5px;float:left">';
    $out .= '<img src="ReadCanonicalFileToImage.php?id='.$id.'" >';
    $out .= '<div style="position:relative;">'.$data.'</div>';
    $out .= '</div>';
    $out .= '</td>';
    $out .= '</tr>';
    $out .= '</table>';
    // Print the HTML table.
    print $out;
    // Disconnect from database.
    oci_close($c);
} else {
    // Assign the OCI error and format double and single quotes.
    $errorMessage = oci_error();
    print htmlentities($errorMessage['message'])."<br />";
}
?>
```

The program reads and assigns the CLOB column to the $data variable, and the item_title column to the $title variable. You should note that there aren't any changes required to the Apache alias or virtual directory configuration for this solution.

The ReadCanonicalFileToImage.php program is

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_459_0.png)

```php
<?php
// Return successful attempt to connect to the database.
if ($c = @oci_new_connect("video","video","video")) {
    // Declare input variables.
    isset($_GET['id']) ? $id = $_GET['id'] : $id = 1021;
    // Declare a SQL SELECT statement returning a CLOB.
    $stmt = "SELECT get_canonical_bfilename('ITEM', 'ITEM_PHOTO', 'ITEM_ID', :id)
         FROM dual";
    // Parse a query through the connection.
    $sth = oci_parse($c,$stmt);
    // Bind PHP variables to the OCI types.
    oci_bind_by_name($s,':id',$id);
    // Execute the PL/SQL statement.
    if (oci_execute($s)) {
        // Return a lob descriptor and free resource as the value.
        while ($lob = oci_fetch($s)) {
            for ($i = 1; $i <= oci_num_fields($s); $i++) {
                if (!oci_field_is_null($s,$i))
                    $data = oci_result($s,$i);
                else
                    $data = "&nbsp;";
            }
            // Print the header first.
            header('Content-type: image/png');
            imagepng(imagecreatefromstring(file_get_contents($data))); }
        // Disconnect from database.
        oci_close($c); }
    else {
        // Assign the OCI error and format double and single quotes.
        $errorMessage = oci_error();
        print htmlentities($errorMessage['message'])."<br />"; }
}
?>
```

The ReadCanonicalFileToImage.php program renders the image by reading the canonical filename. The program then uses the PHP file_get_contents function to read the file into a binary string. The imagecreatefromstring function converts the binary stream to a resource, and the imagepng function converts the resource into a file. Refer back to Figure 10-6, which shows the displayed image from this program.

In this section you have learned how to work with external files—BFILE data types. The examples have taught you how to leverage the locator and extend the database catalog to secure both canonical path names and filenames.

## Review Section

This section has described the following points about working with BFILE types:

- BFILES are physically stored externally while they hold a reference descriptor or locator that is stored in the column.
- A BFILE relies on virtual directories.
- Virtual directories are stored in the database catalog, and they hold the path resolution to find external BFILES.
- You can architect a solution where you can discover the canonical path without hard-coding it, but it requires special grants and synonyms to make it work.

## Understanding the DBMS_LOB Package

Discussions earlier in the chapter rely on elements of the dbms_lob package. These elements include functions, procedures, and package specification constants. This section summarizes the balance of the features in the dbms_lob package, and it is divided into seven subsections, which cover, in order: package constants, package exceptions, opening and closing methods (a term that encompasses functions and procedures), manipulation methods, introspection methods, BFILE methods, and temporary LOB methods.

### Package Constants

There are several package constants that you can use when working with functions and procedures in the dbms_lob package. The general, option type, and option value constants for the dbms_lob package are qualified in Table 10-4. The Database File System (DBFS) constants are qualified in Table 10-8 in the “Security Link Methods” section at the end of this chapter.

| Package Constant | Classification | Type | Value |
| :--- | :--- | :--- | :--- |
| CALL | General | PLS_INTEGER | 12 |
| DEFAULT_CSID | General | INTEGER | 0 |
| DEFAULT_LANG_CTX | General | INTEGER | 0 |
| FILE_READONLY | General | BINARY_INTEGER | 0 |
| LOBMAXSIZE | General | INTEGER | 1.84467e19 |
| LOB_READONLY | General | BINARY_INTEGER | 0 |
| LOB_READWRITE | General | BINARY_INTEGER | 1 |
| NO_WARNING | General | INTEGER | 0 |
| SESSION | General | PLS_INTEGER | 10 |
| TRANSACTION | General | PLS_INTEGER | 11 |
| WARN_INCONVERTIBLE_CHAR | General | INTEGER | 1 |
| OPT_COMPRESS | Option Type | PLS_INTEGER | 1 |
| OPT_DEDUPLICATE | Option Type | PLS_INTEGER | 4 |
| OPT_ENCRYPT | Option Type | PLS_INTEGER | 2 |
| COMPRESS_OFF | Option Value | PLS_INTEGER | 0 |
| COMPRESS_ON | Option Value | PLS_INTEGER | 1 |
| ENCRYPT_OFF | Option Value | PLS_INTEGER | 0 |
| ENCRYPT_ON | Option Value | PLS_INTEGER | 1 |
| DEDUPLICATE_OFF | Option Value | PLS_INTEGER | 0 |
| DEDUPLICATE_ON | Option Value | PLS_INTEGER | 1 |

These constants have various uses inside the package. They should be used in lieu of their numeric equivalents because, while unlikely, Oracle reserves the right to change the values.

There are also four package specification types. Two are structures. A structure is a list of variables organized by position and data type. Structures act like rows of data. The other two types are associative arrays of the base structures. Both the types and structures are limited to uses in your PL/SQL blocks. They are covered next in pairs, the base structure and the associative array.

### BLOB_DEDUPLICATE_REGION Record Structure

The BLOB_DEDUPLICATE_REGION type is a record composed of five fields, as qualified in Table 10-5. The BLOB_DEDUPLICATE_REGION_TAB type is an associative array indexed by PLS_INTEGER.

| Position | Field Name | Data Type |
|---|---|---|
| 1 | LOB_OFFSET | INTEGER |
| 2 | LEN | INTEGER |
| 3 | PRIMARY_LOB | BLOB |
| 4 | PRIMARY_LOB_OFFSET | NUMBER |
| 5 | MIME_TYPE | VARCHAR2(80) |

TABLE 10-5. Field Map of the BLOB_DEDUPLICATE_REGION Record Structure

### CLOB_DEDUPLICATE_REGION Record Structure

The CLOB_DEDUPLICATE_REGION type is a record composed of five fields, as qualified in Table 10-6. The CLOB_DEDUPLICATE_REGION_TAB type is an associative array indexed by PLS_INTEGER.

| Position | Field Name | Data Type |
|---|---|---|
| 1 | LOB_OFFSET | INTEGER |
| 2 | LEN | INTEGER |
| 3 | PRIMARY_LOB | CLOB |
| 4 | PRIMARY_LOB_OFFSET | NUMBER |
| 5 | MIME_TYPE | VARCHAR2(80) |

TABLE 10-6. Field Map of the CLOB_DEDUPLICATE_REGION Record Structure

### Package Exceptions

There are eight exceptions defined in the dbms_lob package. They are covered in Table 10-7. You should try to leverage these exceptions where appropriate in your own code before you create new user-defined exceptions.
