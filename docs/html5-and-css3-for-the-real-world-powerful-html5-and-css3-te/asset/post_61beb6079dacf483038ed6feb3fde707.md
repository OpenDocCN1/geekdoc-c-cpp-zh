
Favorite Color:

![](img/2b138c20966528ff3745bbe6412f8a7f_116_0.png)

Figure 4.10. Chrome's color picker control for the color input type

## Dates and Times

There are new date and time input types, some of which are included in the HTML5 specification, as well as a few others that are still listed in the HTML Living Standard and the HTML5.1 draft that may be at risk. The date and time input types made it into the HTML5 W3C Recommendation, while datetime, datetime-local, month, and week are at risk of being dropped. All date and time inputs accept data formatted according to the ISO 8601 standard.7

Here are the available date and time input types:

- date: comprises the date (year, month, and day), but no time; for example, 2004-06-24.
- time: signifies a time of day using the military format (24-hour clock); for example, 22:00 instead of 10:00 p.m.
- month: only includes the year and month; for example, 2012-12.
- week: covers the year and week number (from 1 to 52); for example, 2011-W01 or 2012-W52.
- datetime: Includes both the date and time, separated by a "T", and followed by either a "Z" to represent UTC (Coordinated Universal Time) or by a time zone specified with a + or - character; for example, "2011-03-17T10:45:5:00" represents 10:45 a.m. on the 17th of March, 2011 in the UTC minus five hours time zone (Eastern Standard Time). This value has been removed from the spec and then added back in. It is currently without support.
- datetime-local: is identical to datetime, except that it omits the time zone; the main difference is that datetime-local is supported in browsers that support date and time, while datetime is not.

The most commonly used of these types is date. The specifications call for the browser to display date controls. At the time of writing, WebKit for iOS, Chrome 20+, and Opera provide calendar controls for most of these values. Internet Explorer 11, Safari for desktop, and Firefox 37 still do not.

Let's change our subscription start date field to use the date input type:

```html
<label for="startdate">Please start my subscription on:</label>
<input type="date" min="1904-03-17" max="1904-05-17"
id="startdate" name="startdate" required aria-required="true"
placeholder="1904-03-17">
```

Now, we'll have a calendar control when we view our form in Opera, Chrome, or iOS WebKit, as shown in Figure 4.11. Unfortunately, it's unable to be styled with CSS at present.

![](img/2b138c20966528ff3745bbe6412f8a7f_118_0.png)

Figure 4.11. A calendar control

For the month and week types, browsers display a similar UI as the date input type, but only allow the user to select full months or weeks. In those cases, individual days are unable to be selected; instead, clicking on a day selects the whole month or week. While `datetime-local` is supported in these browsers, `datetime` is not. `datetime` has been deprecated. `month`, `week`, and `datetime-local` are at risk as well, but have yet to fall to the same fate. Chrome lost support for `datetime` in version 26, Opera in version 15, and Safari in iOS7. Instead of using `datetime` since support should be deprecated, use `date` and `time` as two separate input types.

We recommend including a minimum and maximum when using the `date` input type. As with `number` and `range`, this is done with the `min` and `max` attributes.

The `placeholder` attribute that we added to our start date field earlier is made redundant in browsers supporting the datepicker interface, but it makes sense to leave it in place to guide users of IE, Safari, and Firefox until they implement the date and time controls. Until all browsers support the UI of the new input types, placeholders are a good way to hint to your users what kind of data is expected in those fields. Remember, they’ll just look like regular text fields in nonsupporting browsers.

## Dynamic Dates

In our example, we hardcoded the min and max values into our HTML. If you wanted the minimum to be the day after the current date—which makes sense for a newspaper subscription start date—this would require updating the HTML every day. The best way to handle it is to dynamically generate the minimum and maximum allowed dates on the server side. A little PHP can go a long way:

```php
<?php
function daysFromNow($days){
    $added = ($days * 24 * 3600) + time();
    return date("Y-m-d", $added);
}
?>
```

In our markup where we had static dates, we now dynamically create them with the above function:

```html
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

## Additional New Form Controls in HTML5

We've covered the new values for the input element's type attribute, along with some attributes that are valid on most form elements. But HTML5 web forms still have more to offer us! There are five new form elements in the HTML5 forms specification: datalist, output, keygen, progress, and meter. We covered datalist above. We introduced you to progress and meter in the last chapter as they are often useful outside of forms. So let's recap and take a look at the other two elements.

### The progress and meter Elements

Two of the most well-known HTML5 elements are the progress and meter elements.

The meter element provides for a gauge, displaying a general value within a range. You provide minimum (min) and maximum (max) values, and the required value that falls between those minimum and maximum values. While many think it's a form control with attributes similar to some numeric input types, it has no name attribute and won't be submitted on form submission.

The meter will default the minimum value to 0, or the meter's value, whichever is lower. The maximum value defaults to 1 or the meter's value, whichever is higher. Use meter when there is a minimum value, a maximum value, and optimal values, and the value can go up and down like a test grade, gas tank level, or blood pressure. With these three attributes, browsers that support meter including Android 4.4+ (but not iOS7 or IE11) will show a green gauge.

meter enables us to show when a value is in the right range with the low, high, and optimum values. If the value is between min and low, the meter is yellow. If the value is between the low and high value the meter is green. If the value is between high and max, it will be red. Currently the optimum value has no noticeable effect.

The meter element should not be used to indicate progress; instead, use a progress bar to indicate the percentage of how complete a task is.

Progress attributes include max and value, with progress always being between 0 and 100% complete. The browser calculates what percentage the value is of the maximum and adjusts the length of the progress bar accordingly. It displays a partially filled gray to blue progress bar where it is fully gray at 0% and fully blue at 100%.

If no value is included, the progress bar is indeterminate. Chrome, Opera, Safari, and Firefox display indeterminate progress as animated bars, with IE styling it as animated dots.

Unlike meter, progress heads only in the direction of 100% of the max value. The presentation defaults to inline-block so you can set width and height on progress elements. Height will not change the actual height of the stylized bar (unlike meter) but will add space below it.

### The output Element

The purpose of the output element is to accept and display the result of a calculation. The output element should be used when the user can see the value, but not directly manipulate it, and when the value can be derived from other values entered in the form. An example use might be the total cost calculated after shipping and taxes in a shopping cart.

The output element's value is contained between the opening and closing tags. Generally, it will make sense to use JavaScript in the browser to update this value. The output element has a for attribute, which is used to reference the IDs of form fields whose values went into the calculation of the output element's value.

The output element's name and value are submitted along with the form.

### The keygen Element

The keygen element is a control for generating a public-private key pair8 and for submitting the public key from that key pair. Opera, Chrome, Safari, Android, and Firefox all support this element, rendering it as a drop-down menu with options for the length of the generated keys; all provide different options, though. There is still no support in iOS7 and IE11.

The keygen element introduces two new attributes: the challenge attribute specifies a string that is submitted along with the public key, and the keytype attribute specifies the type of key generated. At the time of writing, the only supported keytype value is rsa, a common algorithm used in public-key cryptography.

### The contenteditable Attribute

While it is always best to use the most appropriate form element for its intended purpose, sometimes the existing form elements fall short of our needs; for example, no form control makes for a good inline WYSIWYG text editor.
