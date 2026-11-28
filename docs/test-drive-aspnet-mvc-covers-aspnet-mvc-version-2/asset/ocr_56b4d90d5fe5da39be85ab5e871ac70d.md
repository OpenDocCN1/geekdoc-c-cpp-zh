Adding the SessionSummary to the Session looks like this:

```
Download controllers/TodoController.cs

Line 1
private void CreateTodo(Todo todo)
2 {
3 Todo.ThingsToBeDone.Add(todo);
4 if (Session["SessionSummary"] == null)
5 Session["SessionSummary"] = new SessionSummary();
6
7 var summary = ((SessionSummary) Session["SessionSummary"]);
8 summary.AddedTodos.Add(todo);
9 }
```

This makes the test pass! Looking at this code, we'll see that we first check whether a Session has been stored in the key SessionSummary on line 4. This check is important to prevent a null object the first time a user adds a todo.

The other code worthy of note is on line 7, where we cast the result from the Session to a SessionSummary that we expect. This is how to retrieve objects from the Session. We don't need to reassign the Session after we modify SessionSummary, because it updates by reference. Now that we have the Session populated with the information we need, we can display it to the user.

# Displaying Session Information

Having all this information in the Session is the first step. The second step is to display the information to users of GetOrganized. In this case we're talking about to-do items, but often we'll have objects that require more than one screen to completely fill in. For example, if your user registration requires a lot of information, it might split up into multiple screens. Using the Session to store the information until all steps are complete prevents against premature database calls.

Now let's display those Todos. We'll need a new controller to display our SessionSummary. Driving this from a test looks like this:

```
Download controllers/SessionControllerTest.cs

Line 1
[Test]
public void Should_Display_SessionSummary_On_Index()
2 {
3 var summary = new SessionSummary {
4 AddedTodos = {
5 new Todo { Title = "Complete Management Report" }
6 };
7 };
```