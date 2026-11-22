

![](img/fd1a045802321d7c8ab685a617971216_573_0.png)

### 图 21.4 显示日期详情，准备添加另一个事件。

![](img/fd1a045802321d7c8ab685a617971216_573_1.png)

### 图 21.5 已添加第二个事件。

Obviously, this is a simple example, but it shows that it is indeed easy to build a calendar-based application in just a few short scripts.

## 在 JavaScript 中创建日历

In order to build the calendar in JavaScript, you do the same things that you do in the PHP:

- Check the user input.
- Build an HTML form.
- Create a calendar table.
- Add events to the calendar.

You just do them in different ways. For this chapter, you learn how to use jQuery to build your calendar in JavaScript; you learned about jQuery in Chapter 10, “The Basics of Using jQuery.”

## 为日历创建 HTML

Let's start by creating the basic HTML for the calendar. Since you'll be using jQuery and some unobtrusive JavaScript, you can create a very minimal HTML document. All of the work will be done by the script. You can find this basic HTML in Listing 21.6:

```
LISTING 21.6 Basic HTML for the JavaScript-based Calendar
1: <!DOCTYPE html>
2: <html lang="en">
3: <head>
4: <title>My Calendar</title>
5: <style type="text/css">
6: table {
7: border: 1px solid black;
8: border-collapse: collapse;
9: margin-top: 1rem;
10: }
11: th {
12: border: 1px solid black;
13: padding: 6px;
14: font-weight: bold;
15: background: #ccc;
16: }
17: td {
18: border: 1px solid black;
19: padding: 6px;
20: vertical-align: top;
21: width: 100px;
22: }
23: </style>
24: <script src="https://code.jquery.com/jquery-3.2.1.min.js"></script>
25: </head>
26: <body>
27: <h1>Select a Month/Year Combination</h1>
28: <form id="datePicker"></form>
29: <div id="myCal"></div>
30:
31: <script>
32: // script will go here!
33: </script>
34: </body>
35: </html>
```

Lines 6-23 are the styles that will be used for the calendar once it's visible. The HTML consists of a header (line 27), a form (line 28), and a <div> container for the calendar (line 29). Lines 31-33 are where the JavaScript will go to build the entire page.

### 构建接受用户输入的表单

The first form to place on the page is the date picker, which we'll now build in JavaScript. This JavaScript function, using jQuery at its base, will go in the <script> area lines 31-33 of Listing 21.6 to build that form. Listing 21.7 shows this JavaScript function.

### 清单 21.7.1 日期选择器的 JavaScript 函数

```
1: function buildDateForm() {
2: var months = ["January", "February", "March", "April", "May", "June", "July",
3: "August", "September", "October", "November", "December"];
4: $("#datePicker").append('<select id="month"></select>');
5: for (var i = 0; i < months.length; i++) {
6: $("#month").append('<option value="' + i + '">' + months[i] + '</option>')
7: }
8: $("#datePicker").append('<select id="year"></select>');
9: for (i = 1990; i < 2021; i++) {
10: $("#year").append('<option value="' + i + '">' + i + '</option>')
11: }
12: $("#datePicker").append('<button id="submit">Go!</button>');
13:
14: // set date to current month and year
15: var d = new Date();
16: var n = d.getMonth();
17: var y = d.getFullYear();
18: $("#month option[value=" + n + "]").prop('selected', true);
19: $("#year option[value=" + y + "]").prop('selected', true);
20: }
```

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

## 创建日历

Once you have the date picker form displaying, you can build the calendar. Like we did with the form, we will add a calendar in a table right inside the empty `div` element in the HTML. The JavaScript functions in a similar way to how the PHP did when building the calendar. Listing 21.7 shows what it looks like.

### 清单 21.7 使用 JavaScript 构建日历

```
1: function calendar(date) {
2:   $("#myCal").empty();
3:   if (date == null) {
4:     date = new Date();
5:   }
6:   day = date.getDate();
7:   month = date.getMonth();
8:   year = date.getFullYear();
9:   months = new Array("January","February","March","April","May","June",
10:     "July","August","September","October","November","December");
11:   this_month = new Date(year, month, 1);
12:   next_month = new Date(year, month + 1, 1);
13:   days = new Array("Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat");
14:   first_week_day = this_month.getDay(); // day of the week of the first day
15:   days_in_this_month = Math.round((next_month.getTime() - this_month.getTime())
16:     / (1000 * 60 * 60 * 24));
17:   $("#myCal").append("<table id='myCalendar'></table>");
18:   $("#myCalendar").append("<thead><tr></tr></thead>");
19:   for (var i=0; i < days.length; i++) {
20:     $("#myCalendar thead tr").append("<th>"+days[i]+"</th>")
21:   }
22:   $("#myCalendar").append("<tbody></tbody>");
23:   $("tbody").append("<tr>")
24:   for(week_day = 0; week_day < first_week_day; week_day++) {
25:     $("tbody tr").append("<td id='"+week_day+"'></td>");
26:   }
27:   week_day = first_week_day;
28:   for (day_counter=1; day_counter <= days_in_this_month; day_counter++) {
29:     week_day %= 7;
30:     if (week_day == 0) {
31:       // go to the next line of the calendar
32:       $("tbody").append("</tr><tr>");
33:     }
34:     $("tbody tr:last").append("<td id='day"+day_counter+"'>" +
35:       day_counter + "</td>");
36:     week_day++;
37:   }
38: }
```

The function begins by ensuring the #myCal element is empty (line 2) using the jQuery empty() method to remove everything inside the named element. Then we create the date (lines 3–8) using the JavaScript Date object. If the calendar function is called without any arguments, we use today’s date as the starting calendar entry.

