```
<table style="width:100%">
<tr>
<td style="width:20%">skinny cell</td>
<td style="width:80%">fat cell</td>
</tr>
</table>
```

Notice that the table is sized to 100%, which ensures the table fills the entire width of the browser window. When you use percentages instead of fixed pixel sizes, the table will resize automatically to fit any size browser window while maintaining the aesthetic balance you’re after. In this case, the two cells within the table are automatically resized to 20% and 80% of the total table width, respectively.

In Listing 6.2, the simple table from Listing 6.1 is expanded to show specific control over table cell widths.

# LISTING 6.2 Specifying Table Cell Widths

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Baseball Standings</title>
</head>
<body>
<h1>Baseball Standings</h1>
<table>
<tr>
<th style="width:35px;">/th>
<th style="width:175px;">Teams</th>
<th style="width:25px;">W</th>
<th style="width:25px;">L</th>
<th style="width:25px;">GB</th>
</tr>
<tr>
<td><img src="losangeles.gif" alt="Los Angeles Dodgers" />/td>
<td>Los Angeles Dodgers</td>
<td>62</td>
<td>36</td>
<td>--</td>
</tr>
<tr>
<td><img src="sanfrancisco.gif" alt="San Francisco Giants" />/td>
<td>San Francisco Giants</td>
<td>54</td>
<td>40</td>
<td></td>
</tr>
</table>
</body>
</html>
```