iterate over the model that contains the customer list.

# LISTING 19.8 The Markup for the Index Page to Show a List of Customers

[Click here to view code image](#)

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
                @Html.DisplayFor(modelItem => item.Email)
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.OptInEmail)
            </td>
            <td>
                @Html.DisplayFor(modelItem => item.Notes)
            </td>
            <td>
                @Html.ActionLink("Edit", "Edit", new { id =
item.Id }) |
                @Html.ActionLink("Delete", "Delete", new { id =
item.Id })
            </td>
        </tr>
    }
</table>
```

+   5. Open _Layout.cshtml and add a link in the navigation bar to Customers as in the following:

[Click here to view code image](#)

```
<li><a asp-controller="Customer" asp-action="Index">Customers</a></li>
```

+   6. Before we create the controller method to handle the request for the