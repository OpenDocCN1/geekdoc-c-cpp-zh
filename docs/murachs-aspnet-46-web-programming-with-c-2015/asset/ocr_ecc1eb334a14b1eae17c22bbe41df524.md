# Some of the HTML for the Future Value form after a post back

```
```html
<body>
<img src="Images/MurachLogo.jpg" alt="Murach Logo"/>
<h1>401K Future Value Calculator</h1>
<form method="post" action=".Default.aspx" onsubmit="javascript:return webForm_OnSubmit();" id="form1">
<div class="aspNetHidden">
<input type="hidden" name="__EVENTTARGET" id="__EVENTTARGET" value="" />
<input type="hidden" name="__EVENTARGUMENT" id="__EVENTARGUMENT" value="" />
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="wGkbSzuo7aJU79TqvVNILyVN0CXSkZCu8c1gQur3918hg..." />
</div>
<script type="text/javascript">
// One of several script elements that contain Javascript code
</script>
<div>
<table class="auto-style1">
<tr>
<td class="auto-style2">Monthly investment</td>
<td>
<select name="ddlMonthlyInvestment" id="ddlMonthlyInvestment" style="height:22px;width:14...">
<option selected="selected" value="50">50</option>
<option value="100">100</option>
<option value="150">150</option>
<option value="200">200</option>
<option value="250">250</option>
<option value="300">300</option>
<option value="350">350</option>
<option value="400">400</option>
<option value="450">450</option>
<option value="500">500</option>
</select>
</td>
</tr>
<tr>
<td class="auto-style2">Annual interest rate</td>
<td>
<input name="txtInterestRate" type="text" value="3.0" id="txtInterestRate" />
</td>
</tr>
<tr>
<td class="auto-style2">Number of years</td>
<td>
<input name="txtYears" type="text" value="10" id="txtYears" />
</td>
</tr>
<tr>
<td class="auto-style2">Future value</td>
<td>
<span id="lblFuturevalue" style="font-weight:bold;">$7,004.54</span>
</td>
</tr>
</table>
</div>
</body>
```
```

# Two ways to view the HTML for a page in a browser

+   - Select the View→Source command from the browser’s menu.
+   - Right-click on the web page and select the View Source command from the shortcut menu.

# Description

+   - When an ASP.NET page is requested by a browser, ASP.NET generates the HTML for the page and returns that HTML to the browser.
+   - View state data is stored in a hidden input field within the HTML. This data is encoded so you can’t read it.
+   - If the page contains validation controls, the HTML for the page contains script elements that include the JavaScript that does the validation.
+   - Values that the user enters into a page are returned to the browser as part of the HTML.