```
document.forms.hero.powers[0].checked = true;
```

Checkboxes can also be checked initially using the checked attribute in the HTML:

```
<input type='checkbox' value='Flight' name='powers'
↩ checked>
```

# Radio Button Input Fields

Radio buttons are created using input fields with type='radio'. Like checkboxes they allow users to check an option as true, but they provide an exclusive choice of options, so only one option can be selected.

This type of mutually exclusive option could be whether a superhero is a hero or a villain... or even an antihero (you know, those who are unable to decide whether to be good or bad!). Add this line of code to the form in hero.html:

```
<p>What type of hero are you?</p>
<label for='hero'>Hero:
<input type='radio' name='category' value='Hero'
↩ id='hero'>
</label>
<label for='villain'>Villain:
<input type='radio' name='category' value='Villain'
↩ id='villain'>
</label>
<label for='anti-hero'>Anti-Hero:
<input type='radio' name='category' value='Antihero'
↩ id='anti-hero'>
</label>
```

All these radio buttons have the same name attribute of category. This is used to group them together — only one radio button can be checked in a group that has