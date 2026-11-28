bring the results into a line-separated format on line 8. The Autocomplete plug-in wants each result on a new line, so we join all the Thought's Names using the String.Join() method. We take all of these results and send them back to the response with the Content(object result) method. The test passes, but we need a way to send users to the actual Thought they selected. Right now we can view a Thought only by Id. The next test will be to let us redirect a request that asks for a Thought by Name and send it to the /View/Thought/Details/Id page.

```
Download qjax/ThoughtControllerFeels.cs

[Test]
public void Should_Find_Thought_By_Name_And_Redirect_To_Details_View()
{
    var routeValueDictionary = new ThoughtController().
        FindDetails("Learn C# 3.5").
        AssertActionRedirect().RouteValues;

    Assert.AreEqual("Details", routeValueDictionary["action"]);
    Assert.AreEqual(1, routeValueDictionary["id"]);
}
```

This tests the ThoughtController action FindDetails(). On line 4, we use a RouteValueDictionary, which is a specialized Dictionary<string, object>. We are testing that the redirect to the details view has the corresponding Id associated with the Thought. The implementation of FindDetails() looks like this:

```
Download qjax/ThoughtController.cs

// GET: /Thought/FindDetails?nameOfThought={name}

public ActionResult FindDetails(string nameOfThought)
{
    var thought = Thought.CurrentThoughts.
        Find(x => x.Name == nameOfThought);

    return RedirectToAction("Details",
        new { id = thought.Id });
}
```

With a simple lambda expression, we can find the associated Id of the Thought. On line 10, we direct to the details view. Note how we use anonymous object notation here to pass in the id to the method. This notation is used throughout MVC to make passing RouteValueDictionary data easier, like how we did for LinkHelper. The test is now passing, and it's time to implement our autocomplete jQuery.