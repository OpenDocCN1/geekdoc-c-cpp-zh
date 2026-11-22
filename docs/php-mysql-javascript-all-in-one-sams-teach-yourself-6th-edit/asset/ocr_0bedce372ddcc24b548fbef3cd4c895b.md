```
<input type="checkbox" id="the_best" name="some_statements[]"
value="It's one of the best sites I've ever seen"
for="the_best">It's one of the best sites I've ever
seen.</label><br>
<input type="checkbox" id="jealous" name="some_statements[]"
value="I sure wish my site looked as good as yours."
for="jealous">I sure wish my site looked as good as
yours.</label><br>
<input type="checkbox" id="no_taste" name="some_statements[]"
value="I have no taste and I'm pretty dense, so your site
didn't do much for me."
for="no_taste">I have no taste and I'm pretty dense, so your
site didn't do much for me.</label></p>
```

In this situation, the screen reader would read the text surrounded by the `<label>` tag, followed by "check box," to alert the user to choose one of the given options. Labels should be used for all form elements and can be styled using CSS in the same manner as other container elements—the styling does not affect the screen reader, but it does help with layout aesthetics and readability.

# Grouping Form Elements

In Listing 15.1, you can see the use of the `<fieldset>` and `<legend>` elements three different times, to create three different groups of form fields. The `<fieldset>` element does just that—it surrounds groups of form elements to provide additional context for the user, whether the user is accessing it directly in a web browser or with the aid of screen-reader software. The `<fieldset>` element just defines the grouping; the `<legend>` element contains the text that will display or be read aloud to describe this grouping, such as the following from Listing 15.1:

```
<fieldset>
<legend>Personal Information:</legend>
<p><label class="question" for="the_name">What is your name?</label>
<input type="text" id="the_name" name="the_name"
placeholder="Enter your full name."
size="50" required autofocus></p>
...
</fieldset>
```

In this situation, when the screen reader reads the `<label>` associated with a form element, as you learned in the preceding section, it also appends the `<legend>` text. In the preceding example, it would be read as "Personal Information. What is your name?" Text box." The `<fieldset>` and `<legend>` elements can be styled using CSS, so the visual cue of the grouped elements can easily be made visible in a web browser (as you saw previously in Figure 15.1).