```
a[href*="cnn.com"] {
 color: red;
}
```

Unfortunately, support for styling form controls is inconsistent across browsers. For example, Apple's Safari and Microsoft Internet Explorer don't always allow changing borders or fonts on input text boxes, buttons, and other controls. We are not going to go into detail about styling controls here, but the References section of this chapter links to a great blog that details many of the pros/cons and browser consistency issues. Nonetheless, since lots of pages have forms, choosing a good set of styles for your form's controls can set it apart and add a lot to the character of your web page. Be sure to test your styled form in a variety of browsers to make sure it looks the way you want.

A common layout for forms is to have labels for each control in a column on the left side, right-aligned, with the form controls themselves in a right-hand column, left-aligned. Many web developers use an HTML element called a table for this. But this is poor style; a table is meant to be used to store an actual table of data, not as a hack to get a layout of rows and columns. We can achieve a layout like this by making our labels float to the left with a specific width and a right text alignment.

Suppose we have a form for signing up users to a forum, and we want to arrange it into a two-column layout as just described. We'll target labels for styling by giving them a class of heading. Example 6.21 shows the form code to be styled, and Figure 6.2 shows its unpleasant appearance.

```
<form action="http://www.webstepbook.com/params.php">
<fieldset>
<legend>New User Signup</legend>
<label class="heading" for="name">Name:</label>
<input type="text" name="name" id="name" /> <br />
<label class="heading" for="address">Address:</label>
<input type="text" name="address" id="address" /> <br />
<label class="heading">Credit Card:</label>
<label><input type="radio" name="cc" value="visa" /> Visa</label>
<label><input type="radio" name="cc" value="mc" /> MasterCard</label>
<br />
<input type="submit" value="Sign Up" />
</fieldset>
</form>
```

# Example 6.21 Form to be styled

![](bbox=[0.08, 0.7, 0.92, 0.82])

# Figure 6.2 Ugly initial form appearance

Example 6.22 shows the necessary CSS code for creating the two-column layout. The key aspect is that all label elements with class of heading are set to float left with a width of 7em and a text-align of right. We've also cleaned up the overall form by putting some borders, margins, and background colors on its elements, as well as a width and centered margin on the overall fieldset. Figure 6.3 shows the much-improved appearance of the form.