
```
<!-- omitted grid code -->
<p>
<%= Html.ActionLink("Create New", "Create",
    null, new { id="Create_Link" }) %>
</p>
<div id="Create_Div" style="display:none">
<%= Html.RenderPartial("CreateElements"); %>
</div>
</asp:Content>
```

We add the partial on line 22 and hide it by setting the **display** attribute to none. This way when the screen loads for the first time, our form doesn't take up all the real estate. We then add a link on line 19 that users can click to reveal or hide the **div**. We put an **id** attribute on the link and the **div** so that we can manipulate them with jQuery.

The first selector on line 8 wires up the click event to the link on the page. This invokes the slideToggle(var speed) to hide or show the **div** with an animation slide effect. What's helpful about this method is it handles both show and hide scenarios. The other selector, on line 10, takes care of graceful degradation by setting the link to reference itself. This way users who don't have JavaScript will still be able to use the old Create.aspx view. In Figure 7.4, on the following page, we can see how the finished slider saves us space on the View/Todo/index.aspx view.

Adding without leaving the screen works well, but you'll notice it's still refreshing the page every time we add a new Todo. Before you can add a jQuery post(), you'll need to modify the TodoController to return some JSON.

```
// POST: /Todo/Create
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(Todo todo)
{
    todo.Validate(ModelState);

    if (ModelState.IsValid)
    {
        CreateTodo(todo);
        if (Request.IsAjaxRequest())
            return Json(todo);
        return RedirectToAction("Index");
    }
    else
        return View();
}
```

![](img/320cd084e0bdaf97366e27906718bb67_156_0.png)

Figure 7.4: jQuery toggling can help free up page real estate.

On line 10, we check whether the request is sent by Ajax using the IsAjaxRequest() method. We talked about this method before in Section 7.1, Working with Ajax, on page 152 but didn't explain how it performs its magic. When a web request is sent via Ajax, it adds the HTTP header X-Requested-With: XMLHttpRequest to let the web server know this is a different kind of request. IsAjaxRequest() is checking for the presence of that header and returns true if it is there. In our case, the Ajax request needs to return our Todo as JSON.

The last thing we have to do is add some jQuery to the Index.aspx page, and we'll have a newly created Todo without a screen refresh.

```
Download ajax/index.aspx
Line 1
<asp:Content ID="Content1"
ContentPlaceHolderID="head" runat="server">
<script type="text/javascript" language="javascript">
$(document).ready(function() {
$("#CreateTodo").submit(function() {
$.post(
$(this).attr("action"),
$("#CreateTodo").serialize(),
);
function(data, textStatus) {
    var html =
        "<tr><td>= id="" + data.Title + """" +
        "<class=\"deleteTodoLink\" href=\"#\"></a>" +
        "<Delete></a></td>" +
        "<td><a href=\"/Todo/Edit/Title=""
        + data.Title + "\"</a></td>" +
        "<td>" + data.Title + "</td></tr>";
    $("html").appendTo($("#main table")).
        effect("highlight", {}, 3000);
    // Return type
    "json"
    );
    return false;
});
```

We want to create a new Todo but also dynamically add it to the HTML Document Object Model (DOM) so the page doesn't have to be refreshed.

First we have to intercept the submit button click on line 5. We use the usual jQuery post() command and grab the URL from the HTML form's action attribute. There is a special method called serialize() that turns your form input tags into a querystring. We do this on line 8 as the sixth parameter to the POST.

The usage of this post() is slightly different from when we deleted a Todo. Here we want a callback from the server on line 11. This method takes the JSONified Todo and inserts it into a new row. The row is attached to the DOM on line 20 with a little jQuery UI effect that highlights the new row. Because we're expecting JSON, we also specify that as the last parameter to the post() on line 23.

We can now add without a page refresh. Highlighting the new row clearly shows the user what they created. However, there is one problem. When you click delete on any of the newly created Todos, nothing happens. This is because the jQuery we wrote to handle delete events only wired up ones that existed when the document loaded. Luckily, jQuery has a very popular plug-in called Live Query that can solve this for us without a fuss.

```
<script type="text/javascript" language="javascript">
$(document).ready(function() {
  $("deleteTodoLink").livequery('click', function() {
    var element = $(this);
    var todoId = element.attr("id");
    
    $.post(
      "Todo/Delete",
      { title: todoTitle },
      function() {
        element.closest("tr").
          fadeOut("slow", function()
          { $(this).remove(); });
      }
    );
  });
});
</script>
</asp:Content>
```

On line 3, we replaced the click(function()) with livequery('click', function(). Live Query works by observing the jQuery DOM manipulation methods like append() and closest() to detect changes to the DOM and rewire events as necessary. So long as the DOM is modified through valid jQuery methods or plug-ins, Live Query is your savior.

With that change at hand, our create and delete with Ajax is complete and functional. Long live Web 2.0!

## Up Next

In this chapter, we learned to use the jQuery Ajax method $.post(). We also saw how jQuery plug-ins save us valuable development time for common features like auto-complete. We saw how using partials reduces code duplication when adding Ajax. Keep in mind that partials are similar to traditional ASP.NET user controls, except they do not have any state or application logic in them.

Next up, you'll find out about the ORM that we'll use to replace these ugly static lists we've been using. No need to dust off those SQL skills, because we're about to learn to use NHibernate.

## Part III

## Integrating with Other Frameworks

> It is a common experience that a problem difficult at night is resolved in the morning after the committee of sleep has worked on it.
> 
> John Steinbeck

## Chapter 8

## Persisting Your Models

Up until now we've been working mostly with MVC on its own. However, no framework is an island, and MVC is no exception. To complete an MVC application from end to end, we'll need to make it work with other frameworks. This part of the book will introduce how to do this with a few frameworks, specifically NHibernate and Castle Windsor. In this part, we'll also work on setting up web services to integrate with other applications.

Although we will work through these particular frameworks, the approach to integration is similar for other frameworks. So, even if you choose to use a different persistence framework, these chapters will provide a reference for how to integrate.

This chapter introduces NHibernate. We've gotten by with using static lists to store our models long enough. It's time to replace them with the NHibernate persistence framework, which saves us valuable time by handling the chore of persisting and retrieving objects from the database. It abstracts Structured Query Language (SQL) and allows us to keep our focus on objects instead. NHibernate translates between our models and the columns and rows in the database.

We'll be covering a lot of ground with NHibernate, so we're going to split the information into the next two chapters. This chapter deals with setting up NHibernate and getting CRUD operations going for the Todo model. You'll see how to use the repository pattern to map your MVC models to be persistible objects by creating a TodoRepository class. You will also see how to configure NHibernate with the help of FluentNHibernate.

In Chapter 9, Integrating Repositories with Controllers, on page 188, we'll join the TodoRepository back into the MVC framework. By the end
