
This web_load_clob_from_file procedure lets you open a CLOB locator and access it from a PHP library file. There are three key features in this procedure. First, the formal parameter on line 3 is a CLOB locator with an IN OUT mode access. Second, the RETURNING INTO clause on line 9 provides a local variable gateway into the SET clause's column variable on line 7. Third, the lack of a COMMIT in the stored procedure leaves the CLOB locked and DML transaction scope open for the external web program.

Now, you need to compile the following stored procedure to manage the upload of BLOB columns in the same video schema in your videodb PDB:

```
SQL> CREATE OR REPLACE PROCEDURE web_load_blob_from_file
 2 ( item_id_in IN NUMBER
 3 , descriptor IN OUT BLOB ) IS
 4 BEGIN
 5 -- A FOR UPDATE makes this a DML transaction.
 6 UPDATE item
 7 SET item_blob = empty_blob()
 8 WHERE item_id = item_id_in
 9 RETURNING item_blob INTO descriptor;
10 END web_load_blob_from_file;
11 /
```

The web_load_blob_from_file procedure mirrors the web_load_clob_from_file procedure with one exception: the IN OUT mode variable is a BLOB, not a CLOB. While it would be awesome if we could define a generic superclass, like LOB, for both BLOB and CLOB data types, it's not currently supported in the Oracle Database 12c database.

## HTML and PHP Components for CLOB and BLOB Uploads

The first step in PHP is to upload the physical file from the client to the server. This requires an HTML form and PHP script file. There are different HTML forms for the CLOB and BLOB data types. Both of the HTML files can be found on the McGraw-Hill Professional website.

This is the important part of the UploadItemDescriptionForm.htm file:

```
<html>
<body>
<form id="uploadForm" action="UploadItemDesc.php"
enctype="multipart/form-data" method="post">
...
</form>
</body>
</html>
```

The action name-value pair instructs the program which PHP file to call when you submit the form. The CLOB upload calls the UploadItemDesc.php file. You can see the rendered page in Figure 10-2, which helps you know what to expect when you test the code.

Figure 10-2 shows this form rendered with the inputs from Table 10-2. The canonical path starts from a mount point in Linux or Unix. The program starts from a logical drive in Windows, known as the htdocs folder. Regardless of your operating system implementation, the Browse button takes you to your GUI file chooser dialog. After you select the file to upload in your file chooser dialog, click the Submit button.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_441_0.png)

FIGURE 10-2. UploadItemDescriptionForm.htm

The only difference between the BLOB and CLOB HTML forms is the action tag, so that all that is displayed for the BLOB form:

```
<form id="uploadForm" action="UploadItemBlob.php"
enctype="multipart/form-data" method="post">
```

You can see the rendered page in Figure 10-3, which helps you know what to expect when you test the code.

Figure 10-3 shows the form with the inputs from Table 10-3. The canonical path starts from a mount point in Linux or Unix. The program starts from a logical drive in Windows, known as the htdocs folder. Regardless of your operating system implementation, the Browse button takes you to your GUI file chooser dialog. After you select the file to upload in your file chooser dialog, click the Submit button.

Both the UploadItemDesc.php and UploadItemBlob.php programs first call a PHP process_uploaded_file function. This function stores the temporary file to the default upload location, which is a temp folder you need to create in the htdocs folder.

After the program copies the file to its controlled location, the program then reads the file contents into memory. It then writes the file content to the database.

| Prompt | Input |
| :--- | :--- |
| Item Number | 1021 |
| Item Title | Harry Potter and the Sorcerer's Stone |
| Select File | {canonical_path}HarryPotterSorcererStone.txt |

TABLE 10-2. Inputs to UploadItemDescriptionForm.htm

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_442_0.png)

FIGURE 10-3. UploadItemBlobForm.htm

The PHP process_uploaded_file function is

```
// Manage file upload and return file as string.
function process_uploaded_file() {
    // Declare a variable for file contents.
    $contents = "";
    // Define the upload filename for Windows or Linux.
    if (ereg("^Win32.*$_SERVER["SERVER_SOFTWARE"]))
        $upload_file = getcwd() . "\\temp\\" . $_FILES["userfile"]["name"];
    else
        $upload_file = getcwd() . "/temp/" . $_FILES["userfile"]["name"];
    // Check for and move uploaded file.
    if (is_uploaded_file($_FILES["userfile"]["tmp_name"]))
        move_uploaded_file($_FILES["userfile"]["tmp_name"], $upload_file);
    // Open a file handle and suppress an error for a missing file.
    if ($fp = @fopen($upload_file, "r")) {
        // Read until the end-of-file marker.
        while (!feof($fp)) {
            $contents .= fgetc($fp);
        }
        // Close an open file handle.
        fclose($fp);
    }
    // Return file content as string.
    return $contents;
}
```

| Prompt | Input |
| :--- | :--- |
| Item Number | 1021 |
| Item Title | Harry Potter and the Sorcerer's Stone |
| Select File | {canonical_path}HarryPotter1.png |

TABLE 10-3. Inputs to UploadItemBlob.htm

The function tests whether the server is a Windows machine before finding the target canonical path for the uploaded file. The function puts the uploaded file in the \temp directory and then it reads the file contents into a string. The function returns the file contents as a string. You should note that PHP strings can be much longer than the 32,767 bytes defined as the maximum PL/SQL string length. In this case, the string is only 6,737 bytes.

After calling the process_uploaded_file function, the next step for the UploadItemDesc.php is to call the web_load_clob_from_file procedure. The program binds the local variables into this anonymous block and then executes the procedure. The :item_desc bind (placeholder) variable passes a locator to the PHP program, and through that locator saves the data:

```
$rlob->save($item_desc);
```

A more complete excerpt follows (and the complete code can be found on the McGraw-Hill professional website):

```
<?php
...
// Declare a PL/SQL execution command.
$stmt = "BEGIN
           web_load_clob_from_file(:id,:item_desc);
           END;";
// Strip special characters to avoid ORA-06550 and PLS-00103 errors.
$stmt = strip_special_characters($stmt);
// Parse a query through the connection.
$s = oci_parse($c,$stmt);
// Define a descriptor for a CLOB.
$rlob = oci_new_descriptor($c,OCI_D_LOB);
// Define a variable name to map to CLOB descriptor.
oci_define_by_name($s,':item_desc',$rlob,SQLT_CLOB);
// Bind PHP variables to the OCI types.
oci_bind_by_name($s,':id',$id);
oci_bind_by_name($s,':item_desc',$rlob,-1,SQLT_CLOB);
// Execute the PL/SQL statement.
if (oci_execute($s,OCI_DEFAULT)) {
   $rlob->save($item_desc);
   oci_commit($c);
   query_insert($id,$title);}
// Disconnect from database.
oci_close($c);
}
...
```

The UploadItemBlob.php program differs from UploadItemDesc.php in four places. The first difference is that it calls the web_load_blob_from_file procedure, like this:

```
// Declare a PL/SQL execution command.
$stmt = "BEGIN
            web_load_blob_from_file(:id,:item_blob);
        END;";
```

The next two differences involve binding the IN OUT mode parameter. It's a BLOB in this case, not a CLOB, so you must use this to define the column mapping:

```
oci_define_by_name($s, ':item_blob', $rblob, SQLT_BLOB);
```

And, you must use this to bind the column mapping:

```
oci_bind_by_name($s, ':item_blob', $rblob, -1, SQLT_BLOB);
```

The final difference deals with the column value being saved in the database:

```
$rblob->save($item_blob);
```

This section has explained how you can load the CLOB and BLOB to the database. The next section explains how you read them from the database.

## HTML and PHP Components for Displaying CLOB and BLOB Columns

The query_insert function call comes after committing the CLOB or BLOB. The UploadItemBlob.php program has the more complete version of the query_insert function. It queries the CLOB value and reuses the surrogate primary item_id key to render the BLOB value.

The full query_insert function follows:

```
function query_insert($id,$title) {
    // Return successful attempt to connect to the database.
    // ($c = @oci_new_connect("video","video","video")) {
    // Declare a SQL SELECT statement returning a CLOB.
    $stmt = "SELECT item_desc FROM item WHERE item_id = :id";
    // Parse a query through the connection.
    $s = oci_parse($c,$stmt);
    // Bind PHP variables to the OCI types.
    oci_bind_by_name($s,':id',$id);
    // Execute the PL/SQL statement.
    if (oci_execute($s)) {
    // Return a LOB descriptor as the value.
    while (oci_fetch($s)) {
        for ($i = 1;$i <= oci_num_fields($s);$i++) {
            if (is_object(oci_result($s,$i))) {
                if ($size = oci_result($s,$i)->size()) {
                    $data = oci_result($s,$i)->read($size);
                    $data = "&nbsp;";
                }
                else {
                    if (oci_field_is_null($s,$i))
```
