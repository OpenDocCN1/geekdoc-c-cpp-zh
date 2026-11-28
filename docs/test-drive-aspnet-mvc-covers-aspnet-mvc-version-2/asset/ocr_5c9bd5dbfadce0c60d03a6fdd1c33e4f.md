```
var actual = (IList) repository.GetAll();
Assert.Contains(todo, actual);
Assert.AreEqual(1, actual.Count);
}
private Todo CreateTodo()
{
    var todo = new Todo {Title = "Build Repositories",
        Outcome = "Database is working"};
    repository.SaveOrUpdate(todo);
    session.Flush();
    return todo;
}
```

On line 12, we create our TodoRepository with an NHibernate ISession in the setup portion of the test fixture. This ensures we’ll get a new repository to test against in every test. When it comes to our create and read test, the first thing we do is perform the create Todo on line 28. We’ve extracted this into a private method called CreateTodo() because every one of our tests, including edit and delete, will need some data to validate that these operations work. Notice how the name of the method is SaveOrUpdate(), because NHibernate will determine this for us based on the mapping we’ve set up already.

Once the Todo is created, we need to force a connection to the database with the Flush() method on the session. NHibernate knows that it’s costly to connect to the database and so tries to minimize the number of times it does this. One way to guarantee that a call is made to the database is to invoke Flush() in our code. For tests this is OK because we’re simulating multiple requests, but for most cases of our production code, we can leave this up to NHibernate to decide when to call out to the database.

With the Todo created, we can now perform our read operation on line 19. This is the second method, GetAll(), that we’ll need to work on to get this test to pass. We’ll assert that the actual Todo is in the collection and that there is only one item in the collection. To get this test passing, we’re going to need to create a base repository class as well as the actual TodoRepository because we don’t want to repeat the same CRUD over and over again. Let’s get part of the test passing by creating the BaseRepository inside Persistence/Repositories in our Web project.