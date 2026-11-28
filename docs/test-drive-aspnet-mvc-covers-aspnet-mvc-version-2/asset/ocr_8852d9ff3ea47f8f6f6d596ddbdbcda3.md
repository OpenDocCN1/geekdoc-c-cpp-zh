to the URL http://localhost/Todo/Convert. This action will create a new Todo from the Thought. The information is posted as hidden fields with the Hidden() method on line 16. The text field Outcome is passed as a regular parameter, unlike the other two fields that will bind to the Todo model.

Now for the conversion itself.

# Converting a Thought into a To-Do

Once we've found a Thought that is actionable, we need to turn it into a Todo. Most of the work of creating a new Todo is already done. However, we need to account for the new properties we've just added, such as Outcome and Topic. Our next test will be to work on the conversion action in the TodoController. After the conversion is complete, we end up redirecting to the ThoughtController's action Process() instead of going to a Convert.aspx view. This is the first time we'll see a controller talking to another controller in MVC.

```
Download workingWithControllers/TodoControllerTest.cs
Line 1 [Test]
public void Should_Convert_A_Thought_To_A_Todo()
{
    var expectedTodo = new Todo
    {
        Title = "Build a killer web site",
        Outcome = "Site has 100 visitors per day",
        Topic = Topic.Topics[0]
    };

    var thought = new Thought
    {
        Name = "Build a killer web site", Topic = Topic.Topics[0]};

    var result = (RedirectToRouteResult) new TodoController().
        Convert(thought, "Site has 100 visitors per day");

    Assert.Contains(expectedTodo, Todo.ThingsToBeDone);
    Assert.IsFalse(Thoughts.Contains(thought));
    Assert.AreEqual("Process", result.RouteValues["action"]);
    Assert.AreEqual("Thought", result.RouteValues["controller"]);
}
```

We are testing that the new Convert() action takes a Thought as well as a Outcome. On line 4, we define the Todo we're expecting. We perform the conversion on line 15. After that, the assertion on line 17 ensures that the old Thought is deleted, and a new Todo is there.