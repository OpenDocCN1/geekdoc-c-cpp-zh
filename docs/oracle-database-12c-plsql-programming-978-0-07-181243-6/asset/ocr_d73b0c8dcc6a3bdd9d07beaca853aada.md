```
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
    $out .= '<tr/>';
    $out .= '<tr/>';
    $out .= '<td class="v">';';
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
    print htmlentities("ErrorMessage [" . $e->getMessage() . "]<br />");
}
?>
```

The program reads and assigns the CLOB column to the $data variable, and the item_title column to the $title variable. You should note that there aren't any changes required to the Apache alias or virtual directory configuration for this solution.

The ReadCanonicalFileToImage.php program is

![](bbox=[0.1, 0.86, 0.15, 0.89])

```
<?php
// Return successful attempt to connect to the database.
if ($c = @oci_new_connect("video","video","video")) {
    // Declare input variables.
```