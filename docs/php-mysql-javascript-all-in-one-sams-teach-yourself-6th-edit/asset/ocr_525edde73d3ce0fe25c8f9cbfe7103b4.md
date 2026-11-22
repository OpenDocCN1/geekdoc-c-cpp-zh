This script works very much like the PHP-based script from earlier in the chapter worked, except that it builds the HTML elements directly into the DOM. Line 4 of Listing 21.7 looks in the page for the element with the ID `datePicker` and adds a `select` element to select the months. Lines 5-7 walk through the array of `months` (lines 2-3) and place them as options for the drop-down menu. Lines 8-11 do the same thing for the year drop-down, except they use a `for` loop to populate the year. Line 12 adds a button to the date picker so that the new values can be submitted. Lines 14-20 set the drop-down menus to the current month and year so the calendar is more user friendly.

If we stopped at this point, the page would remain blank because there is nothing to tell the browser to run the script. For this we need to use the jQuery `$( ).ready()` function, which you learned about in Chapter 10. As a reminder, using this function ensures that scripts only run after everything on the page has rendered; if you try to run scripts before the rest of the page has rendered, this can cause problems. For example, if we tried to run the script in Listing 21.6 before the HTML with the `<form id="datePicker">` element had loaded, the script would fail because there would be no element with that ID on the page.

For our calendar, we want to call the `buildDateForm()` function once the DOM is ready, which looks like this:

```
$( ).ready(function(){
    // build the picker form
    buildDateForm();
});
```

We should add a listener to the function to tell the browser what to do when the form is submitted:

```
// watch for clicks on the submit button
$("#submit").click(function(){
    var newMonth = $("#month").val();
    var newYear = $("#year").val();
    var newDate = new Date(newYear, newMonth, 1);
    calendar(newDate);
    return false;
});
```

This snippet of JavaScript checks for clicks on any element with the ID `#submit`. It then creates a new date with the submitted values and submits them to the calendar script, which redraws the calendar. The return false; is important so that the browser doesn't try to submit the form to the server. Let's put these pieces together in the next section.

# Creating the Calendar

Once you have the date picker form displaying, you can build the calendar. Like we did with the form, we will add a calendar in a table right inside the empty `div` element in the HTML. The JavaScript functions in a similar way to how the PHP did when building the calendar. Listing 21.7 shows what it looks like.