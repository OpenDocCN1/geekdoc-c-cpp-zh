```
```
</div>
</div>

<div class="row col-md-4">

<!-- pace calculation results -->
<div id="paceDisplay" style="display: none;">
<hr />
<p><strong>Calculated pace (mins/mile):</strong></p>
<span class="pace" id="pace"></span>
<button type="button" class="btn btnSave" id="btnSave">save</button>
</div>

<!-- results log -->
<div id="logDisplay" style="display: none;">
<hr />
<p><strong>Pace log (date, dist, time, pace):</strong></p>
<ul id="logData"></ul>
<button type="button" class="btn" id="btnClear">clear</button>
</div>
</div>

<!-- the footer -->
<div id="footer"></div>

</div>
```
```

+   2. The header and footer `<div>` tags in Listing 25.1 are empty. This is because our app is being designed to work like a website in that it will contain multiple pages. Each page will have a common header and footer. (We will look at building a single-page application with Cordova in a coming section.) We will write some simple jQuery to add the header and footer to these `<div>` sections.
+   Start by adding a new page to the application for the navigation. You can do so by right-clicking the www folder in Solution Explorer and choosing Add, New Item. Select the HTML Page template. Name the page navbar.html.
+   Repeat this process for a page named footer.html.

+   3. Open navbar.html and add a standard Bootstrap navbar. This will contain the main header for the application as well as three navigational elements (Home, About, Contact). The following shows an example.

Click here to view code image

```
```
<div class="navbar navbar-inverse navbar-fixed-top">
<div class="container">
<div class="navbar-header">
<button type="button" class="navbar-toggle" data-toggle="collapse" data-
```
```