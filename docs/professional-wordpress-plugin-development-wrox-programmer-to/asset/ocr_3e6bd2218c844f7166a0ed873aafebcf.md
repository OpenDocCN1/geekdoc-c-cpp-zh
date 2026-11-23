```
```
?>
<div class="wrap">
<h2>Create New Site</h2>
<form method="post">
<table class="form-table">
<tr valign="top">
<th scope="row">
<label for="fname">Domain:</label>
</th>
<td>
<td><input maxlength="45" size="25" name="domain"
value="<?php echo DOMAIN_CURRENT_SITE; ?>*" />
</td>
</tr>
<tr valign="top">
<th scope="row"><label for="fname">Path:</label></th>
<td><input maxlength="45" size="10" name="path" />
</td>
</tr>
<tr valign="top">
<th scope="row"><label for="fname">Title:</label></th>
<td><input maxlength="45" size="25" name="title" />
</td>
</tr>
<tr valign="top">
<th scope="row">
<label for="fname">User ID:</label>
</th>
<td>
<td><input maxlength="45" size="3" names="user_id" />
</td>
</tr>
<tr valign="top">
<td>
<input type="submit" name="create_site"
value="Create Site" class="button-primary" />
<input type="submit" name="reset" value="Reset"
class="button-secondary" />
</td>
</tr>
</table>
</form>
</div>
<?php
} else {
echo '<p>Multisite is not enabled</p>';
}
}
?>
```
```