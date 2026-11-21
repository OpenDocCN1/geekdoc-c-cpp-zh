```
@model IEnumerable<AspNet5Unleashed.Models.Customer>

@{
    ViewBag.Title = "Customers";
}

<h2>@ViewBag.Title</h2>

<a asp-controller="Customer" asp-action="Create">Create New</a>

<table class="table">
    <thead>
        <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Opt In</th>
            <th>Notes</th>
        </tr>
    </thead>
    <thead>
    @foreach (var item in Model)
    {
        <tr id="row-@item_Id">
            <td>
```