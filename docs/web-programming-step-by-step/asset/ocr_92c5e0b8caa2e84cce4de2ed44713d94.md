```
<form action="form-validation.php" method="post">
<div><em>City:</em> <input name="city" /></div>
<div><em>State:</em> <input name="state" size="2" maxlength="2" /></div>
<div><em>ZIP:</em> <input name="zip" size="5" maxlength="5" /></div>
<div><input type="submit" /></div>
</form>
```

![](bbox=[0.04, 0.15, 0.3, 0.24])

# Example 15.10 A simple form to be validated

The basic idea of server-side validation is simple. Your PHP code can examine the values that arrive from the client's browser, and if your page doesn't like the values for whatever reason, you can display an error message and re-prompt the user rather than proceeding with the input given. Example 15.11 demonstrates the idea by checking for empty/falsey city values, for state codes that are not two characters in length, and for zip codes that are not five characters in length.

```
$city = $_POST["city"];
$state = $_POST["state"];
$zip = $_POST["zip"];
if (strlen($city) || strlen($state) != 2 || strlen($zip) != 5) {
    print "Error, invalid city/state/zip submitted.";
}
```

# Example 15.11 Manual validation by testing input values

So what should the code do if the data is invalid? Printing an error message is one option, but this is not very elegant. Most pages re-display the form with a descriptive error message, informing the user of what input was invalid and how to correct the situation. Figure 15.8 shows an example from an actual bank web site when its account creation form is submitted with invalid data. You can emulate similar behavior in your code using the material seen in the past chapters of this textbook.

![](bbox=[0.2, 0.64, 0.8, 0.8])

# Figure 15.8 Bank web site form with validation

Exactly what sort of response your application should take on invalid data depends on the kind of input and what value was submitted. Often displaying an error message and re-displaying the input form is a good approach. Users generally appreciate it if your application pre-fills in the portions of the form that were filled in properly, leaving only the invalid portions blank. This way the user does not need to re-type the entire form's data to re-submit the form.