# Common CSS classes for working with HTML tables

| Class | Description |
| :--- | :--- |
| table | Provides default styling for an HTML table element. |
| table-bordered | Adds a border around the table and between cells. |
| table-striped | Adds alternating colors to the table rows. |
| table-hover | Makes the color of a row change when you hover over it. |
| table-condensed | Reduces the amount of cell padding to make the table more compact. |
| table-responsive | Adds horizontal scrolling to the table when the viewport narrows so the data in the columns doesn’t roll over. Applied to a div element that contains a table element that uses the Bootstrap table class. |

# A table with default styling

| Department | Phone Number |
| :--- | :--- |
| General | 555-555-5555 |
| Customer Service | 555-555-5556 |
| Billing and Accounts | 555-555-5557 |

```
<table class="table">
<thead>
<tr><th>Department</th><th>Phone Number</th></tr>
</thead>
<tbody>
<tr><td>General</td><td>555-555-5555</td></tr>
<tr><td>Customer Service</td><td>555-555-5556</td></tr>
<tr><td>Billing and Accounts</td><td>555-555-5557</td></tr>
</tbody>
</table>
```

# A condensed table with a border and alternating stripes

| Department | Phone Number | Extension |
| :--- | :--- | :--- |
| General | 555-555-5555 | 1 |
| Customer Service | 555-555-5555 | 2 |
| Billing and Accounts | 555-555-5557 | 3 |

```
<table class="table table-striped table-bordered table-condensed">...
```

# Description

+   * You must include the thead and tbody elements in your table for the Bootstrap table classes to work properly.
+   * To use these elements with the Table server control, you set the value of the TableSection property of the TableHeaderRow element to “TableHeader”.