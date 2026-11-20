```
hero.origin = form.origin.value;
```

It is also possible to change the value in the form directly:

```
form.origin.value = 'Born as Kal-El on the planet
↵ Krypton...';
```

The initial value of a text area can be set in the HTML by placing the text between
the opening and closing tags:

```
<textarea name='origin' rows='20' cols='60'>Born as
↵ Kal-El on the planet Krypton...</textarea>
```

# Buttons

We've already used a button to submit a form, but there are different types of
buttons. The default type is submit, which is why we didn't have to specify the
type in the search example at the start of the chapter. Another type we've already
seen is reset, which will reset all the form fields to their initial settings. Let's add
a reset button to our example by adding the following line to hero.html, just
before the submit button:

```
<button type="reset">Reset</button>
```

Now have a go at filling in part of the form and pressing the reset button; all the
form fields should clear. Remember: this is _not_ recommended good practice for
usability reasons!

The other type is simply button. This doesn't need to be inside a form element
and has no default behavior. It simply creates a clickable button that can have an
event listener attached to it: