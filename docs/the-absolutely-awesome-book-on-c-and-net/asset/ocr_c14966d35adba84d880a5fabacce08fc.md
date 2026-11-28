You might be concerned that returning an IQueryable<T> will make it more difficult to create a repository implementation for testing purposes. Inside a testing repository, we will typically use a local data source which will perform faster and is easier to seed with specific test data. However, when using LINQ with local data sources, the IEnumberable<T> interface is used by default and can't be returned directly as an instance of IQueryable<T>.

Fortunately, there's a convenient extension method available to convert any IEnumberable<T> instance to an IQueryable<T> instance which will simply call the corresponding extension methods of the original IEnumberable<T> instance:

```
IQueryable<Person> querablelist = new List<Person>().
AsQueryable();
```

With all of the above in mind, I believe that it's a better idea to return an IEnumberable<T> instead of IQueryable<T> in most cases. It will make your life easier in the long run.

There are exceptions to this, e.g. internal helper methods for composing queries. Since these methods cannot be accessed directly by external callers, the queries are entirely under your control. Therefore, the above-mentioned advantages of IEnumberable<T> don't apply to them.

In the repository methods so far, we have ignored how the DbContext instance is instantiated and when it gets disposed. However, because of deferred execution, incorrect handling of its lifetime can quickly cause issues. For example, let's look at the following naive implementation with the repository method instantiating and disposing the DbContext:

```
public static IEnumberable<Person>
GetPersonsInternalContext(Expression<Func<Person, bool>> predicate)
{
    using (var context = new PersonContext())
    {
        return context.Persons.Where(predicate);
    }
}
```

This wrapped query only gets executed when the result is enumerated, i.e. in the calling code: