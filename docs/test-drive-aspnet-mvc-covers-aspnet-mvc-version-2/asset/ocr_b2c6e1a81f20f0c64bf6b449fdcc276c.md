# Joe Asks...

# Where Are Your Interfaces?

Most of the time when you see the Repository pattern implemented, you're going to see a lot of matching interfaces. For example, the TodoRepository will implement ITodoRepository. This leads to code navigation hell, because when you are following code in the IDE, you are brought to the interface, not the concrete implementation. Having all these interfaces also violates the true reason we have an interface as a language feature. Interfaces are for when you have more than one implementation to a common problem. When it comes to the Repository pattern, most applications use a single ORM.

The reason you'll see an interface for each repository stems from a limitation of older mocking frameworks. A mocking framework like NMock* is only able to mock out interfaces. Luckily, we're using Rhino Mocks, which lets you mock out anything with virtual methods. That's why for GetOrganized we're not going to carry on this proliferation of useless interfaces.

+   * http://www.nmock.org

```
Assert.Contains(toModify, actual);
Assert.IsFalse(actual.Contains(originalTodo));
}
```

To test that editing works, we need to create a new Todo. We then reload it from the database, make some changes to it, and save it back again. We'll verify those changes were committed to the database. On line 4, we create our test Todo. After creating our model, we need to clear the NHibernate Session cache on line 6. The method Clear() removes all items in the cache, allowing us to simulate that our changes are getting persisted to the database. After we load back the Todo from the database, we modify its Outcome and save our changes on line 10. We explicitly flush and clear the session to ensure that the edits get back to the database. We then load them back and assert that the change we made happened. We also check that the original Todo is no longer there in order to rule out the case of creating two Todos instead of updating the existing one. The test requires a new method, GetAll(), on line 8, which we'll need to implement in the BaseRepository to get this test to compile.