

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>Biking Ride Log - Average Speed</title>
</head>
<body>
<div id="header"
style="background-color: lightgray; padding: 20px 20px 20px 20px;">
<a href="Index.html" class="hlink">VS Unleashed</a>&nbsp;|&nbsp;
<a href="About.html" class="hlink">About</a>
</div>
<div id="content">
<hr />
<h1 class='pageTitle'>Calculate Average Speed</h1>
<form action="/" method="post">
<label>Distance: </label>
<input id="distance" type="text" name="distance" value="" />
<br />
<label>Time (minutes): </label>
<input id="time" type="text" name="time" value="" />
<br />
<div id="calculation">
<label>Average speed (miles/hour): </label>
<label id="averageSpeed"></label>
</div>
</form>
</div>
<div id="footer">
<hr />
<footer>
<p>&copy; 2015 - VS Unleashed</p>
</footer>
</div>
</body>
</html>
```

```javascript
window.addEventListener('load', winLoad);

function winLoad() {
var distTxt = document.getElementById('distance');
var timeTxt = document.getElementById('time');

distTxt.addEventListener('blur', calculateSpeed);
timeTxt.addEventListener('blur', calculateSpeed);
}

function calculateSpeed(e) {

var dist = document.getElementById('distance').value;
var time = document.getElementById('time').value;

if (!isNaN(dist) && !isNaN(time)) {
    var avg = document.getElementById('averageSpeed');
    avg.textContent = (dist / (time / 60));
}
}
```

```html
<input id="distance" type="text" name="distance" value="" onblur="javascript: calculateSpeed();" />
<input id="time" type="text" name="time" value="" onblur="javascript: calculateSpeed();" />
```

```javascript
distTxt.onblur = calculateSpeed;
timeTxt.onblur = calculateSpeed;
```

```javascript
var sel = $('div > h1.pageTitle');
```

```javascript
var sel = $('a, .pageTitle');
```

```javascript
var sel = $('a:contains("ride")');
```

```javascript
var sel = $('#userForm :input')
```

```javascript
var sel = $('#navbar').children('li');

sel.each(function () {
if ($(this).text().substring(0, 4) == 'View') {
$(this).children().addClass('alink');
}
});
```

```javascript
var sel = $('#navbar').children('li');
var ht = sel.html();
```

```html
<a href="Index.html" class="hlink">View logs by month</a>
```

```javascript
$('#navbar').children('li').text();
```

```javascript
var val = $('#distance').val();
```

```javascript
$('.pageTitle').text('New Page Title');
$('#distance').val('50');
```

```javascript
$('#navbar').append('<li>Import ride date from race computer</li>');
```

```javascript
$('#navbar').html(function () {
    return '<strong>' + $(this).html() + '</strong>';
});
```

```javascript
$('.pageTitle').attr('id', 'page-title');
alert($('#page-title').text());
```

```css
.danger { border: 1px solid #ff0000; }
```

```javascript
function calculateSpeed(e) {

var dist = $('#distance');
var time = $('#time');
var avg = $('#averageSpeed');

//Clear average speed.
avg.text('');

//Validate each text object and store it in an error array.
var err = [false, false];
err[0] = isErr(dist);
err[1] = isErr(time);

if (!err[0] && !err[1]) {
    avg.text((dist.val() / (time.val() / 60)));
}
}

function isErr(inputCheck) {
inputCheck.removeClass('danger');
if ($.isNumeric(inputCheck.val()) == false) {
    inputCheck.addClass('danger');
    return true;
}
return false;
}
```

```javascript
var clr = $('#header').css('background-color');
```

```javascript
$('#footer').css('background-color', clr);
```

```javascript
$(document).ready(function () {
    $('#footer').css('background-color', 'lightgray');
});
```

```javascript
$(document).ready(function () {
    $('#distance').on('blur', calculateSpeed);
    $('#time').on('blur', calculateSpeed);
});
```

```javascript
$(function () {
    $('#distance').blur(calculateSpeed);
    $('#time').blur(calculateSpeed);
});
```

```javascript
$('#calculation').show('slow');
```

```html
<link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.css" />
<link rel="stylesheet" href="~/css/site.css" />
```

```html
<script src="/lib/bootstrap/js/bootstrap.js"></script>
```

```html
<div class="col-md-4 col-sm-6">
```

```html
<div class="col-md-4 col-md-offset-0 col-sm-6 col-sm-offset-3">
```

```html
<p class="text-muted">Contact us; we ...</p>
```

```html
<div class="row">
  <div class="col-md-7">
  </div>
  <div class="col-md-4 col-md-offset-1">
  </div>
</div>
```

@{
    ViewBag.Title = "Contact";
}

## @ViewBag.Title

联系我们；我们很乐意与用户交流。

```html
<div class="row">
 <div class="col-md-4 col-md-7">
 <p class="lead">Use this form to ...</p>
 </div>
 <div class="col-md-4 col-md-offset-1">
```

## Address, Phone, and Email

One Microsoft Way.<br /> Redmond, WA 98052-6399<br /> <abbr title="Phone">P:</abbr> 425.555.0100

<strong>支持:</strong> <a href="mailto:Support@example.com">Support@example.com</a><br /> <strong>市场:</strong> <a href="mailto:Marketing@example.com">Marketing@example.com</a>

Please use the contact form to ...

</div>
</div>
```

```html
<div class="form-group">
<label for="name" class="control-label">Name</label>
<input type="text" name="name" class="form-control" placeholder="your name" />
</div>
```

```html
<div class="form-group">
  <label for="feedback" class="control-label">Feedback</label>
  <textarea name="feedback" class="form-control"
    placeholder="your feedback" rows="6" cols="40"></textarea>
</div>
```

```html
<input type="submit" class="btn" value="Send" />
```

```html
<div class="form-group">
<label class="control-label">Reason</label>
</div>
```

```html
<button class="btn" id="selectedBtn">Select</button>
```

```html
<button class="btn" data-toggle="dropdown">
<span class="caret"></span>
</button>
```

```html
<div class="form-group">
    <label class="control-label">Reason</label>
    <div class="dropdown">
        <button class="btn" id="selectedBtn">Select</button>
        <button class="btn" data-toggle="dropdown">
            <span class="caret"></span>
        </button>
        <ul class="dropdown-menu" id="reasonsList">
            <li><a href="#">Question</a></li>
            <li><a href="#">Comment</a></li>
            <li><a href="#">Error</a></li>
        </ul>
    </div>
</div>
```

@section Scripts {
<script type="text/javascript">
$(document).ready(function () {
var resultBtn = $("#selectedBtn");
$("#reasonsList li a").on("click", function () {
var selected = $(this).text();
resultBtn.text(selected);
});
});
</script>
}

```html
<div class="navbar navbar-default navbar-fixed-top">
```

```css
.navbar-default {
    background-color: azure;
}

.navbar-default .navbar-brand {
    color: black;
}
```

```json
{
 "version": "0.0.0",
 "name": "",
 "devDependencies": {
 "grunt": "0.4.5",
 "grunt-bower-task": "0.4.0",
 "grunt-uglify": "~1.2.0"
 }
}
```

@{
    ViewBag.Title = "Basic Knockout Sample";
}

<h2>@ViewBag.Title</h2>

<p>距离（英里）: <span data-bind="text: distance"></span></p>

<p>时间（分钟）: <span data-bind="text: time"></span></p>

<hr />

<p><strong>计算配速（分钟/英里）: <span></span></strong></p>

@section Scripts {
    <script type="text/javascript">
        function BasicViewModel () {
            this.time = '100';
            this.distance = '10';
        }

        //Activates knockout.js
        ko.applyBindings(new BasicViewModel ());
    </script>
}

<p>距离（英里）: <input type="text" data-bind="value: distance" /></p>
<p>时间（分钟）: <input type="text" data-bind="value: time" /></p>
<hr />
<p><strong>计算配速（分钟/英里）:
<span data-bind="text: pace"></span></strong>
</p>

