
## Creating a Simple Calendar

### What You'll Learn In This Chapter:

- How to build a simple calendar script in both PHP and JavaScript
- How to view and add events in your calendar

This chapter pulls together the skills you've learned so far regarding the PHP language and building small CRUD applications—those that create, retrieve, update, and delete data. In this chapter, you continue your learning in the context of creating a small calendar application.

### Building a Simple Display Calendar

You'll build upon language constructs and functionality you've learned throughout this book to build a calendar that displays the dates for any month between 1990 and 2020. Those are randomly selected years and have no significance—you can make your calendar go from 1980 to 2025 if you want, and any other range of dates that makes sense to you. The user can select both month and year with pull-down menus, and the dates for the selected month will be organized according to the days of the week.

In this script, we work with two variables—one for month and one for year—that are supplied by user input. These pieces of information are used to build a timestamp based on the first day of the selected month. If user input is invalid or absent, the default value is the first day of the current month.

### Checking User Input

When the user accesses the calendar application for the first time, no information will have been submitted. Therefore, we must ensure that the script can handle the fact that the variables for month and year might not be defined. We could use the isset() function for this because it returns false if the variable passed to it has not been defined. However, let's use the checkdate() function instead, which not only will see whether the variable exists but will also do something meaningful with it—namely, validate that it is a date. Listing 21.1 shows the fragment of code that checks for month and year variables coming from a form and then builds a timestamp based on them.

### LISTING 21.1 Checking User Input for the Calendar Script

```php
<?php
if ((isset($_POST['month'])) || (isset($_POST['year']))) {
$monthArray = getdate();
$month = $monthArray['mon'];
$year = $monthArray['year'];
} else {
$month = $_POST['month'];
$year = $_POST['year'];
}
$start = mktime(12, 0, 0, $month, 1, $year);
$firstDayArray = getdate($start);
?>
```

Listing 21.1 is a fragment of a larger script, so it does not produce any output itself. But it's an important fragment to understand, which is why it sits all alone here, ready for an explanation.

In the if statement on line 2, we test whether the month and year have been provided by a form. If the month and year have not been defined, the mktime() function used later in the fragment will not be able to make a valid date from undefined month and year arguments.

If the values are present, we use getdate() on line 3 to create an associative array based on the current time. We then set values for $month and $year ourselves, using the array's mon and year elements (lines 4 and 5). If the variables have been set from the form, we put the data into $month and $year variables so as not to touch the values in the original $_POST superglobal.

Once we are sure we have valid data in $month and $year, we can use mktime() to create a timestamp for the first day of the month (line 10). We will need information about this timestamp later on, so on line 11, we create a variable called $firstDayArray that stores an associative array returned by getdate() and based on this timestamp.

### Building the HTML Form

We now need to create an interface by which users can ask to see data for a month and year. For this, we use SELECT elements. Although we could hard-code these in HTML, we must also ensure that the pull-downs default to the currently chosen month, so we will dynamically create these pull-downs, adding a SELECT attribute to the OPTION element where appropriate. The form is generated in Listing 21.2.

### LISTING 21.2 Building the HTML Form for the Calendar Script

```php
<?php
if ((!isset($_POST['month'])) || (!isset($_POST['year']))) {
    $nowArray = getdate();
    $month = $nowArray['mon'];
    $year = $nowArray['year'];
} else {
    $month = $_POST['month'];
    $year = $_POST['year'];
}
$start = mktime(12, 0, 0, $month, 1, $year);
$firstDayArray = getdate($start);
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <title><?php echo "Calendar: ".$firstDayArray['month']." ".
    ?><?php echo $firstDayArray['year']; ?></title>
</head>
<body>
<h3>Select a Month/Year Combination</h3>
<form method="post" action="<?php echo $_SERVER['PHP_SELF']; ?>">
<?php
<select name="month">
$months = Array("January", "February", "March", "April", "May",
    "June", "July", "August", "September", "October", "November", "December");
for ($x=1; $x <= count($months); $x++) {
    echo "<option value=\"$x\"";
    if ($x == $month) {
        echo " selected";
    }
    echo ">".$months[$x-1]."</option>";
}
?>
</select>
<select name="year">
<?php
for ($x=1990; $x<=2020; $x++) {
    echo "<option";
    if ($x == $year) {
        echo " selected";
    }
    echo ">$x</option>";
}
?>
</select>
<button type="submit" name="submit" value="submit">Go!</button>
</form>
</body>
</html>
```

Having created the $start timestamp and the $firstDayArray date array in lines 2-11, let's begin to write the HTML for the page. Notice that we use $firstDayArray to add the month and year to the TITLE element on lines 16 and 17.

Line 20 is the beginning of our form. To create the SELECT element for the month pull-down, we drop back into PHP mode on line 22 to write the individual OPTION tags. First, for display purposes, we create in lines 23 and 24 an array called $months that contains the names of the 12 months. We then loop through this array, creating an OPTION tag for each name (lines 25-31).

This is an overcomplicated way of writing a simple SELECT element were it not for the fact that we are testing $x (the counter variable in the for statement) against the $month variable on line 27. If $x and $month are equivalent, we add the string SELECTED to the OPTION tag, ensuring that the correct month will be automatically selected when the page loads. We use a similar technique to write the year pull-down on lines 36-42. Finally, back in HTML mode, we create a submit button on line 45.

We now have a form that can send the month and year parameters to itself and will default either to the current month and year or the month and year previously chosen. If you save this listing as dateselector.php, place it in your web server document root, and access it with your web browser, you should see something like Figure 21.1. (Your month and year might differ.)

![](img/fd1a045802321d7c8ab685a617971216_560_0.png)

FIGURE 21.1 The calendar form.

### Creating the Calendar Table

We now need to create a table and populate it with dates for the chosen month. We do this in Listing 21.3, which represents the complete calendar display script.

Although line 2 is new, lines 3-64 should be familiar from your work with Listing 21.2, with some style sheet entries added in lines 19-35. That addition in line 2 simply defines a constant variable (in this case, ADAY—for "a day") with a value of 86400. This value represents the number of seconds in a day, which the script uses later.

### LISTING 21.3 The Complete Calendar Display Script

```php
<?php
define("ADATE", (60*60*24));
if ((!isset($_POST['month'])) || (!isset($_POST['year']))) {
    $nowArray = getdate();
    $Month = $nowArray['mon'];
    $Year = $nowArray['year'];
} else {
    $Month = $_POST['month'];
    $Year = $_POST['year'];
}
$start = mktime(12, 0, 0, $month, 1, $year);
$firstDayArray = getdate($start);
?>
<!DOCTYPE html>
<html>
<head>
    <title><?php echo "Calendar: ".$firstDayArray['month']." ".$firstDayArray['year']; ?></title>
    <style type="text/css">
    table {
        border: 1px solid black;
        border-collapse: collapse;
    }
    th {
        border: 1px solid black;
        padding: 6px;
        font-weight: bold;
        background: #ccc;
    }
    td {
        border: 1px solid black;
        padding: 6px;
        vertical-align: top;
        width: 100px;
    }
    </style>
</head>
<body>
    <h1>Select a Month/Year Combination</h1>
    <form method="post" action="<?php echo $_SERVER['PHP_SELF']; ?>">
    <select name="month">
    <?php
    $Months = Array("January", "February", "March", "April", "May",
    "June", "July", "August", "September", "October", "November", "December");
    for ($x=1; $x <= count($months); $x++) {
    echo "<option value=\"$x\">";
```
