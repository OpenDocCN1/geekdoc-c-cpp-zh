```
{
 editedBook.Validate(ModelState);
 if (ModelState.IsValid)
 {
 // ...
 }
 return View(editedBook);
}
```

# Client-Side Validation

In many cases, most of the simple validation rules can be checked at the client side without a round-trip to the server. It’s very easy to use JavaScript-based client-side validation with MVC 2. When you created the ASP.NET MVC 2 web application, the required JavaScript files were copied into the Scripts folder. You can easily add client-side validation support to your views. For example, you can modify the main content of the Create.aspx file, as the following code extract shows:

```
<asp:Content ID="Content2" ContentPlaceHolderID="MainContent" runat="server">
<script src="<%=Scripts/MicrosoftAjax.js %>" type="text/javascript"></script>
<script src="<%=Scripts/MicrosoftMvcValidation.js %>" type="text/javascript"></script>
<% Html.EnableClientValidation(); %>
<h2>Create</h2>
<% using (Html.BeginForm()) {
 (%>
<fieldset>
<legend>New Book Attributes</legend>
<div class="editor-label">
<%= Html.LabelFor(model => model.Author) %>
</div>
<div class="editor-field">
<% // Other fields are omitted from this listing -->
</fieldset>
<% } %>
<div>
<%= Html.ActionLink("Back to List", "Index") %>
</div>
</asp:Content>
```

You must add only the two <script> tags and use the <% Html.EnableClientValidation %> tag. The next time you run the application, model rules defined by the Book metadata are validated at the client side.

However, there are two important things you should be aware of when using the client-side validation:

+   The custom validation code you implemented explicitly at the server side (for example, the rule checking of future publication dates) is not checked — and so its failure is not indicated — at the client side. When client-side validation rules succeed, then the model data is sent to the server, and the server-side validation happens there.