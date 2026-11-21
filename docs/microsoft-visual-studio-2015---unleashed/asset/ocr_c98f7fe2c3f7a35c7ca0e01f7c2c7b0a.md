```
@model IEnumerable<WebApiClient.Models.Customer>
@{
    ViewBag.Title = "Customers";
}
<h2>Customers</h2>
<p>
    @Html.ActionLink("Create New", "Create")
</p>
<table class="table">
    <thead>
        <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Opt In</th>
            <th>Notes</th>
        </tr>
    </thead>
@foreach (var item in Model)
{
    <tr>
        <td>
            @Html.DisplayFor(modelItem => item.Name)
        </td>
        <td>
            @Html.DisplayFor(modelItem => item.BMail)
```