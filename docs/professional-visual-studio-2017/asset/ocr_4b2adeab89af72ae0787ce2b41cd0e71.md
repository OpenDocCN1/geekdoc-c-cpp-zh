```
Function Create(<Bind(Exclude:="id")> ByVal product As Product)
    If (Not ModelState.IsValid) Then
        Return View()
    End If

    Using db As New ProductsDataContext
        db.Products.InsertOnSubmit(product)
        db.SubmitChanges()
    End Using
    Return RedirectToAction("List")
End Function
```

**NOTE**
There are two Create action methods here. The first one simply renders the Create view. The second one is marked up with an HttpPostAttribute, which means that it can be selected only if the HTTP request uses the POST verb. This is a common practice in designing ASP.NET MVC websites. In addition to HttpPostAttribute there are also corresponding attributes for the GET, PUT, and DELETE verbs.

# Model Binders

The process to create the new Product instance is the responsibility of a model binder. The model binder matches properties in the HTTP POST data with properties on the type that it is attempting to create. This works in this example because the template that was used to generate the Create view renders the HTML INPUT fields with the correct name as this snippet of the rendered HTML shows:

# HTML

```
<p>
    <label for="ProductID">ProductID:</label>
    <input id="ProductID" name="ProductID" type="text" value="" />
</p>
<p>
    <label for="Name">Name:</label>
    <input id="Name" name="Name" type="text" value="" />
```