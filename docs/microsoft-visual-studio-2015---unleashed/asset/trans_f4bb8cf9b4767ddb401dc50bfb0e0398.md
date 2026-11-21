

```razor
@model int?

<hr />
<h3>Confirm Delete</h3>

@if (Model != null || Model != 0)
{
<p>Are you sure you wish to delete this customer?</p>
@Component.Invoke("CustomerDetails", Model)
<br />
<b>@Html.ActionLink("Delete", "Delete", new { id = Model })</b>
}
else
{
<div>Customer not found.</div>
}
```

```csharp
public IActionResult ConfirmDelete(int id)
{
    return View(id);
}
```

```html
<a asp-controller="Customer" asp-action="ConfirmDelete"
asp-route-id="@item.Id">Confirm Delete</a>
```

```csharp
services.AddEntityFramework()
    .AddSqlServer()
    .AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(Configuration
    ["Data:DefaultConnection:ConnectionString"]))
    .AddDbContext<CustomerDbContext>(options =>
    options.UseSqlServer(Configuration
    ["Data:DefaultConnection:ConnectionString"]));
```

```csharp
protected override void OnConfiguring(
    DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder.UseSqlServer(@"Server=(localdb)\\ProjectsV12;
    Database=AspNet5Unleashed;Trusted_Connection=True;
    MultipleActiveResultSets=true");
}
```

```
dnx . gen -name CustomerController --model Customer -dataContext
CustomerDbContext
```

```razor
@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial"); }
}
```

```html
<script type="text/javascript">
//my client-side code
</script>
```

```html
`<script type="text/javascript">
    alert('hello world');
</script>`
```

```html
<script src="~/lib/jquery/jquery.js"></script>
```

```csharp
delegate int search(string text);

static void Main(string[] args)
{
    string[] bikes = new string[]
    { "BMX", "10-Speed", "Cruiser", "Road", "Mountain" };
    var searchBike = "Road";

    //Lambda expression using a delegate
    search findBike = (string text) =>
    {
        for (int i = 0; i < bikes.Length; i++)
        {
            if (text == bikes[i])
            {
                return i;
            }
        }
        return -1;
    };

    Console.WriteLine("Bike found at: " + findBike(searchBike).ToString());
    Console.ReadLine();
}
```

```javascript
var bikes =
  [ "BMX", "10-Speed", "Cruiser", "Road", "Mountain" ];
var searchBike = "Road";

//Assign a function to a variable.
var findBike = function(text) {
  for (i = 0; i < bikes.length; i++)
  {
    if (text == bikes[i])
    {
      return i;
    }
  }
  return -1;
};

alert("Bike found at: " + findBike(searchBike));
```

```javascript
//Calculate average speed using named function.
function averageSpeed(distanceMiles, timeMinutes) {
return distanceMiles / (timeMinutes / 60)
}
```

```
var speed = averageSpeed(22, 90);
```

```javascript
//Calculate average speed with function expression.
var speed = function(distanceMiles, timeMinutes) {
    return distanceMiles / (timeMinutes / 60)
}
var mySpeed = speed(22, 90);
```

```javascript
var bikeSpeed = (function (distanceMiles, timeMinutes) {
return distanceMiles / (timeMinutes / 60)
})(22, 90);

alert(bikeSpeed);
```

```javascript
var ride = {
    bikeType: 'Road',
    weather: 'Clear',
    distanceMiles: 22,
    timeMinutes: 90,
    averageSpeed: function () {
        return this.distanceMiles / (this.timeMinutes / 60);
    }
}
```

```javascript
var ride = { };

ride.bikeType = 'Road';
ride.weather = 'Clear';
ride.distanceMiles = 22;
ride.timeMinutes = 90,
ride.averageSpeed = function () {
return this.distanceMiles / (this.timeMinutes / 60);
};
```

```javascript
var ride = new Object();

ride.bikeType = 'Road';
ride.weather = 'Clear';
ride.distanceMiles = 22;
ride.timeMinutes = 90,
ride.averageSpeed = function () {
return this.distanceMiles / (this.timeMinutes / 60);
};
```

```javascript
function Ride(bikeType, weather, distanceMiles, timeMinutes) {
this.bikeType = bikeType;
this.weather = weather;
this.distanceMiles = distanceMiles;
this.timeMinutes = timeMinutes,
this.averageSpeed = function () {
return this.distanceMiles / (this.timeMinutes / 60);
};
}

var myRide = new Ride('Road', 'Clear', 22, 90);
```

```javascript
myRide.ToString = function () {
return 'Bike type: ' + this.bikeType + ' Weather: ' +
this.weather + ' Average Speed: ' + this.averageSpeed();
};

alert(myRide.ToString());
```

```
var rnd = Math.floor((Math.random() * 10) + 1);
```

```javascript
var today = new Date();
alert(today.toDateString());
```

```javascript
window.alert('Hello World');
```

```javascript
var isConfirmed = window.confirm('Are you sure?');
if (isConfirmed) {
    //Do something on true.
}
```

```javascript
var newWin = window.open("home/about", "newWin",
    "width=400, height=500", false);
newWin.focus();
```

```html
<a href="javascript:this.window.close();">Close</a>
```

```javascript
var winWidth = 400;
var winHeight = 500;

var left = (window.screenLeft + 50);
var top = (window.screenTop + 50);

window.open('home/about', 'newWin', 'resizable=no,' +
'width=' + winWidth + ', height=' + winHeight +
', top=' + top + ', left=' + left, false);
```

```html
<a href="javascript:this.window.history.back();">« Back</a>
<a href="javascript:this.window.history.forward();">»Forward ></a>
```

```html
<a href="javascript:window.location.reload();">Refresh</a>
```

```javascript
if (screen.colorDepth <= 8) {
//Load a logo optimized for 8-bit screens.
}
else {
//Load a logo optimized for modern screens.
}
```

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>Biking Ride Log - Home</title>
</head>
<body>
<div id="header"
style="background-color: lightgray; padding: 20px 20px 20px 20px;">
<a href="Index.html" class="hlink">VS Unleashed</a>&nbsp;|&nbsp;
<a href="About.html" class="hlink">About</a>
</div>
<div id="content">
<hr />
<h1 class='pageTitle'>Biking Ride Log</h1>
<ul id="navbar">
<li><a href="Index.html" class="hlink">View logs by month</a></li>
<li><a href="Rides.html" class="hlink">Log new ride</a></li>
<li><a href="About.html" class="hlink">
Edit ride options / metadata</a></li>
</ul>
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
var divh = document.getElementById('header');
```

```javascript
var divh = document.querySelector('#header');
```

```javascript
var hTitle = document.querySelector('.pageTitle');
```

```
document.querySelector('div > h1.pageTitle')
```

```
document.querySelector('#myform input[type="checkbox"]:checked')
```

```javascript
var divh = document.getElementById('header');
var anchor = divh.querySelector('a');
```

```javascript
var cssList = document.getElementsByClassName('hlink');
```

```javascript
var tbl = document.getElementById('bikes-table');
var rws = tbl.getElementsByTagName('tr');
for (var i = 0; i < rws.length; i++) {
    //Take some action with the row.
}
```

```javascript
var listItems = document.querySelectorAll('#content > ul > li');
```

```javascript
var list = document.getElementById('navbar');

for (var i = 0; i < list.childNodes.length; i++) {
var listItem = list.childNodes[i];
if (listItem.nodeName == 'LI') {
//Do something with each list item ...
alert(listItem.textContent);
}
}
```

```javascript
var titleNode = document.querySelector('div > h1');
titleNode.textContent = "Bike Page Title";
```

```javascript
var titleNode = document.querySelector('div > h1');
if (titleNode.getAttribute('class') == 'pageTitle') {
    titleNode.setAttribute('style', 'font-size: xx-large; color: red;');
}
```

```javascript
//Add an HREF to the DOM.
var hlink = document.createElement("a");
hlink.href = "Map.html";
hlink.setAttribute('class', 'hlink');
```

```javascript
//Create text for the link.
var linkTxt = document.createTextNode("Map new ride");
```

```javascript
//Add text to the link.
hlink.appendChild(linkTxt);
```

```javascript
//Create a list item and add the HREF.
var listItem = document.createElement("li");
listItem.appendChild(hlink);
```

```javascript
//Find the list on the page.
var list = document.getElementById('navbar');
```

```javascript
//Add the li link to the list.
navbar.appendChild(listItem);
```

