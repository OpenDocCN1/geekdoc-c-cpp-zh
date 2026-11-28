# 4.1 Creating Topics

Every thought has a category of what it relates to. Examples might be Work, Personal, Business Ideas, or Professional Development. This helps us keep track of all the things we need to get done in our busy lives.

The model of a Topic will consist of a topic name and a color. The color will visually distinguish topics from one another. Our first test will be to verify that a list of topics can be displayed when the view is rendered:

```
[TestFixture]
public class TopicControllerTest
{
    [Test]
    public void Should_Have_List_Of_Topics_With_Name_And_Color()
    {
        var topic = new Topic { Id = 1, Color = Color.Red, Name = "Work" };
        var model =
            ((ViewResult) new TopicController().Index()).ViewData.Model;
        Assert.AreEqual(topic, ( (List<Topic>) model)[0]);
    }
}
```

The code here is similar to how we listed TodoController back in Section 3.2, Our First Test, on page 47. We set up the expectation that the model will be assigned when we call the action Index() on line 9. The next line then asserts that the Topic is the same as we expected.

This test does not yet compile. We need to implement the TopicController and Topic classes. If we try to follow the same implementation as we did with TodoController, we’re going to run into a problem. It’s not wrong to implement the TopicController and the TodoController the same way, because the real problem rests with the Topic class.

The test will fail because we are asserting that a Topic is equal to another Topic. By default all classes, including Topic, do not know how to do that. If you’ve implemented the Equals() method before, then this concept might not be new to you. Overriding Equals() is a common side effect of working with TDD in .NET.

Think of our application like an onion with the controller code on the outside. You write a test for the first layer of the onion, but that makes you realize you need the second layer, or in this case, the model. However, to get the test for the second layer working, you need to comment out the first layer because all the code is in the same assembly, and