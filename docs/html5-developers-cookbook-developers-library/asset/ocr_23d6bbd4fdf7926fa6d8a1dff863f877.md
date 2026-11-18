```
```html
<li><label for="select">Select</label>
<select id="select">
<option>Option 1</option>
<option>Option 2</option>
<option>Option 3</option>
<option>Option 4</option>
</select></li>
<li><input type="submit" value="Submit" /></li>
<li><input type="reset" value="Reset" /></li>
</ul>
</fieldset>
</form>
```
```

There are several new input types in HTML5 that are useful for creating forms or updating old forms. They will make your job as a developer easier but will also help the user enter correct data.

# BEGINNER RECIPE:
Creating a Form to Collect Contact Information

Listing 5.2 uses three of the new input types to gather user contact information: email, tel, and url. Take a look at the code; the input types are highlighted in bold and are discussed further in the sections that follow.

# Listing 5.2 Contact Form with New HTML5 form Elements

```
```html
<form>
<fieldset>
<legend>Contact information</legend>
<ul>
<li>
<label for="email">Email</label>
<input required type="email" id="email" name="email" />
</li>
<li>
<label for="tel">Telephone number</label>
<input required type="tel" id="tel" name="tel" />
</li>
<li>
<label for="url">Website</label>
<input required type="url" id="url" name="url" />
</li>
</ul>
<input type="submit" value="Submit this" />
</fieldset>
</form>
```
```