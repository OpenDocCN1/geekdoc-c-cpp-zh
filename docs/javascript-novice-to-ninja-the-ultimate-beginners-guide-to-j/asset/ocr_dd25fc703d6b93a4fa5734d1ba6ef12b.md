the menu.form.city.selectedIndex would return 2 because it's the third option in the list. This can then be used to access the actual text contained in the selected option:

```
form.city.options[form.city.selectedIndex].text
```

From the example above, it should be clear that you can access the text of any option using index notation. For example, the following code returns the text from the first option:

```
form.city.options[0].text
<< "Choose a City"
```

# Text Areas

A <textarea> element is used to enter long pieces of text over multiple lines such as a comment or blog post. They work in much the same way as input fields. We access them using the name attribute, and use the value property to see what text was entered.

For example, we can add a text area to our form so the origin story of our superhero can be entered. Add the following lines of code to the form in hero.html:

```
<label for='origin'>Origin Story:
<textarea id='origin' name='origin' rows='20'
cols='60'></textarea>
</label>
```

The text entered into this text area can now be added as a property of the hero object by placing the following line of code to the makeHero() function in main.js: