```
<form action="process.php" method="post">
<div>
<input type="radio" name="ccard" value="visa" checked="checked" />
Visa
<input type="radio" name="ccard" value="mastercard" /> MasterCard
<input type="radio" name="ccard" value="discover" /> Discover <br />
Credit card number:
<input type="text" name="ccnumber" size="20" /> <br />
<label>
<input type="checkbox" name="express" />
Express shipping? ($10 extra)
</label> <br />
<input type="submit" />
</div>
</form>
```

+   - The parameter named ccard has value mastercard
+   - The parameter named cnumber has value 4000100020003000
+   - The parameter named express has value on

# Example 6.33 Processing form with checkbox

If the box is unchecked when the form is submitted, the parameter express will not be submitted and therefore there will be no value at index "express" in the $_POST array. In that case we would instead see the output shown in Example 6.34.

+   - The parameter named ccard has value mastercard
+   - The parameter named cnumber has value 4000100020003000

# Example 6.34 Form output when checkbox is unchecked

Your form-processing code probably should produce different output for express vs. non-regular customers. You might be tempted to write a statement such as:

```
if ( $_POST["express"] == "on") { # this does not work
}
```

![](bbox=[0.86, 0.66, 0.94, 0.7])

However, this code will cause warning messages to appear if the user does not check the box. Because express may not be submitted, there might not be a value stored in $_POST at index ["express"]. And if a variable is unset like that, you can't check to see if it is equal to a value like "on". PHP has a function named isset that you can use to test whether a given variable has been set and has any value. The proper test is the following:

```
if ( isset($_POST["express"]) ) {
... 
}
```

Example 6.35 shows a new version of process.php demonstrating a test that uses isset to display a different message to express customers. The output shown is what would appear if the user