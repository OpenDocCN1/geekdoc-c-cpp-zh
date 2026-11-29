```
}
return result;
}
```

Suppose that we want to make modifications to getDeadTime, but we don't care about updateScheduleItem. It would be nice not to have to deal with the dependency on the database at all. We could try to use Expose Static Method (345), but we are using many non-static features of the Scheduler class. Break Out Method Object (330) is another possibility, but this is a rather small method, and those dependencies on other methods and fields of the class will make the work more involved than we want it to be just to get the method under test.

Another option is to pull up the method that we care about into a superclass. When we do that, we can leave the bad dependencies in this class, where they will be out of the way for our tests. Here is what the class looks like afterward:

```
public class Scheduler extends SchedulingServices
{
  public void updateScheduleItem(ScheduleItem item)
    throws SchedulingException {
    ...
  }

  private void validate(ScheduleItem item)
    throws ConflictException {
    // make calls to the database
    ...
  }
  ...
}
```

We've pulled getDeadtime (the feature we want to test) and all of the features it uses into an abstract class.

```
public abstract class SchedulingServices
{
  protected List items;

  protected boolean notShared(ScheduleItem item) {
    ...
  }

  protected int getClockTime() {
    ...
  }

  protected int getStandardFinish(ScheduleItem item) {
    ...
  }
```