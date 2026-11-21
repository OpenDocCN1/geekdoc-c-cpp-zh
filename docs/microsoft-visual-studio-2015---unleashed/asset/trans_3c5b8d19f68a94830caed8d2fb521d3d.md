

```
using (StringReader reader = new StringReader(code))
{
    string line;

    while ((line = reader.ReadLine()) != null)
    {
        if (line.TrimStart().StartsWith("//"))
        {
            count++;
        }
    }

    return count;
}
}
}
}
```

{
  "customer": {
    "name": "Jane Smith",
    "id": 123456,
    "age": 38,
    "contact": {
      "street": "One Microsoft Way",
      "city": "Redmond",
      "state": "Washington",
      "postalCode": "98052",
      "email": [
        "jsmith@contoso.com",
        "jane@fabrikam.com"
      ]
    }
  }
}

@light-gray: #d5d5d5;
body {
  background-color: @light-gray;
}

var gulp = require("gulp"),
rimraf = require("rimraf"),
fs = require("fs"),
less = require("gulp-less");

```javascript
var gulp = require("gulp"),
    rimraf = require("rimraf"),
    fs = require("fs"),
    less = require("gulp-less");

eval("var project = " + fs.readFileSync("./project.json"));

var paths = {
    bower: "./bower_components/",
    lib: "./" + project.webroot + "/lib/"
};

gulp.task("less", function () {
    return gulp.src("./Assets/site.less")
        .pipe(less())
        .pipe(gulp.dest("./wwwroot/css"));
});

gulp.task("clean", function (cb) {
    rimraf(paths.lib, cb);
});
```

```javascript
gulp.task("copy", ["clean"], function () {
    var bower = {
        "bootstrap": "bootstrap/dist/**/*.{js,map,css,ttf,svg,woff,eot}",
        "bootstrap-touch-carousel": "bootstrap-touch-carousel/dist/**/*.{js,css}",
        "hammer.js": "hammer.js/hammer*.{js,map}",
        "jquery": "jquery/jquery*.{js,map}",
        "jquery-validation": "jquery-validation/jquery.validate.js",
        "jquery-validation-unobtrusive": "jquery-validation-unobtrusive/jquery."
    }

    for (var destinationDir in bower) {
        gulp.src(paths.bower + bower[destinationDir])
            .pipe(gulp.dest(paths.lib + destinationDir));
    }
});
```

body {
    background-color: #d5d5d5;
}

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNet.Mvc;

namespace AepNet5Unleashed.Controllers
{
    public class HomeController : Controller
    {
        public IActionResult Index()
        {
            return View();
        }

        public IActionResult About()
        {
            ViewBag.Message = "Your application description page.";
            return View();
        }

        public IActionResult Contact()
        {
            ViewBag.Message = "Your contact page.";

            return View();
        }

        public IActionResult Error()
        {
            return View("~/Views/Shared/Error.cshtml");
        }
    }
}
```

@{
    ViewBag.Title = "About";
}
<h2>@ViewBag.Title.</h2>
<h3>@ViewBag.Message</h3>

<p>使用此区域提供其他信息。</p>

```csharp
using System;

namespace AspNet5AppSample.Models
{
    public class Customer
    {
        public int Id { get; set; }

        public string Name { get; set; }
        public string Email { get; set; }

        public bool OptInEmail { get; set; }

        public string Notes { get; set; }
    }
}
```

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace AspNet5AppSample.Models
{
    public class Customer
    {
        [Key]
        public int Id { get; set; }

        [Required]
        public string Name { get; set; }

        [Required, EmailAddress(
            ErrorMessage ="Please use email format, name@domain.com")]
        public string Email { get; set; }

        public bool OptInEmail { get; set; }

        [StringLength(maximumLength:250)]
        public string Notes { get; set; }
    }
}
```

```csharp
using System;
using Microsoft.Data.Entity;

namespace AspNet5AppSample.Models
{
    public class CustomerDBContext : DbContext
    {
        public DbSet<Customer> Customers { get; set; }
    }
}
```

services.AddEntityFramework()
    .AddSqlServer()
    .AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(Configuration
    ["Data:DefaultConnection:ConnectionString"]))
    .AddDbContext<CustomerDbContext>(options =>
    options.UseSqlServer (Configuration
    ["Data:DefaultConnection:ConnectionString"]));

dnx . ef migration add InitialSchema -c CustomerDbContext

dnx . ef migration apply -c CustomerDbContext

```csharp
using Microsoft.AspNet.Mvc;

namespace AspNet5AppSample.Controllers
{
    public class CustomerController : Controller
    {
        //GET: </controller>/
        public IActionResult Index()
        {
            return View();
        }
    }
}
```

private CustomerDbContext db;

public CustomerController(CustomerDbContext context)
{
    db = context;
}

```csharp
public IActionResult Index()
{
    return View(db.Customers);
}
```

public IActionResult Create()
{
    return View();
}

public IActionResult Edit(int id)
{
    Customer customer =
        db.Customers.FirstOrDefault(x => x.Id == id);

    if (customer == null)
    {
        return HttpNotFound();
    }

    return View(customer);
}

[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Edit(
    [Bind(new string[] { "Id", "Name", "Email", "OptInEmail", "Notes"})]
    Customer customer)
{
    if (ModelState.IsValid)
    {
        db.Customers.Update(customer);
        db.SaveChanges();
        return RedirectToAction("Index");
    }
    return View(customer);
}

[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Create(
    [Bind(new string[] { "Name", "Email", "OptInEmail", "Notes"})]
    Customer customer)
{
    if (ModelState.IsValid)
    {
        db.Customers.Add(customer);
        db.SaveChanges();
        return RedirectToAction("Index");
    }
    return View(customer);
}

public IActionResult Delete(int id)
{
    Customer customer =
        db.Customers.FirstOrDefault(x => x.Id == id);
    db.Customers.Remove(customer);
    db.SaveChanges();

    return RedirectToAction("Index");
}

<input type="text" name="Notes" maxlength="250" value="一些备注 ..." />

<form id="form-create" action="create" method="post">

<div class="float-left">
<p>&copy; @DateTime.Now.Year - VS Unleashed</p>
</div>

@using System.Security.Principal

@if (User.Identity.IsAuthenticated)
{
    using (Html.BeginForm("LogOff", "Account", FormMethod.Post,
        new { id = "logoutForm", @class = "navbar-right" }))
    {
        @Html.AntiForgeryToken()
        <ul class="nav navbar-nav navbar-right">
        <li>
            @Html.ActionLink("你好 " + User.Identity.GetUserName() +
                "!", "Manage", "Account", routeValues: null,
                htmlAttributes: new { title = "Manage" }))
            </li>
            <li><a href="javascript:document.getElementById('logoutForm').submit ()">
 注销</a></li>
        </ul>
    }
}
else
{
    <ul class="nav navbar-nav navbar-right">
    <li>@Html.ActionLink("注册", "Register", "Account", routeValues: null,
        htmlAttributes: new { id = "registerLink" })</li>
    <li>@Html.ActionLink("登录", "Login", "Account", routeValues: null,
        htmlAttributes: new { id = "loginLink" })</li>
    </ul>
}

@{
    ViewBag.Title = "主页";
    var requestTime = DateTime.Now.TimeOfDay;
}

@if(WebSecurity.IsAuthenticated) {
    @: 当前时间： <br /> @DateTime.Now
}

@Html.DropDownList(name: "Confirmed", selectList: confirmOptions)

```html
<select id="Confirmed" name="Confirmed">
<option value="1">Yes</option>
<option value="2">No</option>
<option value="3">Maybe</option>
</select>
```

@{
List<SelectListItem> confirmOptions = new List<SelectListItem>();
confirmOptions.Add(new SelectListItem { Text = "是", Value = "1" });
confirmOptions.Add(new SelectListItem { Text = "否", Value = "2" });
confirmOptions.Add(new SelectListItem { Text = "也许", Value = "3" });
}

