# Edge Cases and Unit Testing

You might have wondered while writing this code, what happens when you've run out of Thoughts and the list is empty? In this case, we'd write another test that specifies that condition and make the code work for it. For example, you might redirect the user to the main page of the application and post a warning to TempData saying that there are no more thoughts to process. We call this an edge case. Using TDD helps you work through these cases one at a time. Having a full suite of tests that covers all the edge cases ensures your code is evolving without producing as many defects.

To deal with the new properties, we're first going to have to modify the Todo class:

```
Download workingWithControllers/Todo.cs

public class Todo
{
    // ...
    // add new fields
    public string Outcome { get; set; }
    public Thought Topic { get; set; }
    // ... implement equals
}
```

We needed to modify our original Todo to allow for the new fields, as well as implement the Equals() method (omitted from the earlier code). Here we added two new fields to the todo class: Outcome, a string, and Topic, a Thought. This lets us map the fields over from a Thought.

Now, on to the TodoController's Convert() action:

```
Download workingWithControllers/TodoController.cs

public ActionResult Convert(Thought thought, string outcome)
{
    var newTodo = new Todo
    {
        Title = thought.Name,
        Outcome = outcome,
        Topic = Topic,
        Topics.Find(topic =>
        topic.Id == thought.Topic.Id)
    };
}
```