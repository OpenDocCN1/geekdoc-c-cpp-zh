# Dynamic Dates

In our example, we hardcoded the min and max values into our HTML. If you wanted the minimum to be the day after the current date—which makes sense for a newspaper subscription start date—this would require updating the HTML every day. The best way to handle it is to dynamically generate the minimum and maximum allowed dates on the server side. A little PHP can go a long way:

```
<?php
function daysFromNow($days){
    $added = ($days * 24 * 3600) + time();
    return date("Y-m-d", $added);
}
?>
```

In our markup where we had static dates, we now dynamically create them with the above function:

```
<li>
    <label for="startdate">Please start my subscription on:
    </label>
    <input type="date" min="<?php echo(daysFromNow(1)); ?>"
    max="<?php echo(daysFromNow(91)); ?>" id="startdate"
    name="startdate" required aria-required="true"
    placeholder="<?php echo(daysFromNow(1)); ?>">
</li>
```

This way, the user is limited to entering dates that make sense in the context of the form.

You can also include the step attribute with these input types. For example, step="7" on date will limit the user to selecting only one day per week: the particular weekday depends on the min if one is present, or is the current day of the week if none is present. On time input, the step attribute must be expressed in seconds, so adding step="900" on the time input type will cause the input to step in increments of 15 minutes.

# Additional New Form Controls in HTML5

We've covered the new values for the input element's type attribute, along with some attributes that are valid on most form elements. But HTML5 web forms still