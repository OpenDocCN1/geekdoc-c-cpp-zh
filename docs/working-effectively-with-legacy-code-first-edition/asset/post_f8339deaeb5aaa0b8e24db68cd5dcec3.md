
we want to test. Objects inside of other objects—it seems like a big onion. Here is an example of this sort of problem.

We have a class that displays a SchedulingTask:

```java
public class SchedulingTaskPane extends SchedulerPane
{
    public SchedulingTaskPane(SchedulingTask task) {
        ...
    }
}
```

To create it, we need to pass it a SchedulingTask, but to create a SchedulingTask, we have to use its one and only one constructor:

```java
public class SchedulingTask extends SerialTask
{
    public SchedulingTask(Scheduler scheduler, MeetingResolver resolver)
    {
        ...
    }
}
```

If we discover that we need more objects to create Schedulers and MeetingResolvers, we're liable to pull our hair out. The only thing that keeps us from total despair is the fact that there has to be at least one class that doesn't require objects of another class as arguments. If there isn't, there is no way the system could ever have compiled.

The way to handle this situation is to take a close look at what we want to do. We need to write tests, but what do we really need from the parameters passed into the constructor? If we don't need anything from them in the tests, we can Pass Null (111). If we just need some rudimentary behavior, we can use Extract Interface (362) or Extract Implementer (356) on the most immediate dependency and use the interface to create a fake object. In this case, the most immediate dependency of SchedulingTaskPane is SchedulingTask. If we can create a fake SchedulingTask, we can create a SchedulingTaskPane.

Unfortunately, SchedulingTask inherits from a class named SerialTask, and all it does is override some protected methods. All of the public methods are in SerialTask. Can we use Extract Interface (362) on SchedulingTask, or do we have to use it on SerialTask, too? In Java, we don't. We can create an interface for SchedulingTask that includes methods from SerialTask also.

Our resulting hierarchy looks like Figure 9.3.

Figure 9.3 SchedulingTask.

In this case, we are lucky that we are using Java. In C++, unfortunately, we can't handle this case like this. There is no separate interface construct. Interfaces are typically implemented as classes containing only pure virtual functions. If this example were ported to C++, the SchedulingTask would become abstract because it inherits a pure virtual function from ISchedulingTask. To instantiate a SchedulingTask, we'd need to provide a body for run() in SchedulingTask, which delegates to the run() from SerialTask. Fortunately, that would be easy enough to add. Here is what it looks like in code:

```cpp
class SerialTask
{
public:
    virtual void run();
    ...
};
```

> The Case of the Onion Parameter

```cpp
class ISchedulingTask
{
public:
    virtual void run() = 0;
    ...
};
```

```cpp
class SchedulingTask : public SerialTask, public ISchedulingTask
{
public:
    virtual void run() { SerialTask::run(); }
};
```

In any language where we can create interfaces or classes that act like interfaces, we can systematically use them to break dependencies.

## The Case of the Aliased Parameter

Often when we have parameters to constructors that get in the way, we can get past the problem by using *Extract Interface* (362) or *Extract Implementer* (356). But sometimes this isn't practical. Let's take a look at another class in that building permit system that we saw in a previous section:

```java
public class IndustrialFacility extends Facility
{
    Permit basePermit;

    public IndustrialFacility(int facilityCode, String owner,
        OriginationPermit permit) throws PermitViolation {
        Permit associatedPermit =
            PermitRepository.GetInstance()
                .FindAssociatedFromOrigination(permit);

        if (associatedPermit.isValid() && permit.isValid()) {
            basePermit = associatedPermit;
        } else if (permit.isValid()) {
            permit.validate();
            basePermit = permit;
        } else {
            throw new PermitViolation(permit);
        }
    }
    ...
}
```

We want to instantiate this class in a harness, but there are a couple of problems. One is that we are accessing a singleton again, PermitRepository. We can get past that problem by using the techniques we saw in the earlier section “The Case of the Irritating Global Dependency.” But before we even get to that problem, we have another. It is hard to make the origination permit that we need to pass into the constructor: OriginationPermits have horrible dependencies. The immediate thought that I have is “Oh, I can use Extract Interface on the OriginationPermit class to get past this dependency,” but it isn’t that easy. Figure 9.4 shows the structure of the Permit hierarchy.

> **The Case of the Aliased Parameter**

![](img/2c3232c7e7bbc3c19011dd22ad42a873_156_0.png)

Figure 9.4 The Permit hierarchy

The IndustrialFacility constructor accepts an OriginationPermit and goes to the PermitRepository to get an associated permit; we use a method on PermitRepository that accepts an OriginationPermit and returns a Permit. If the repository finds the associated permit, it saves it to the permit field. If it doesn't, it saves the OriginationPermit to the permit field. We could create an interface for OriginationPermit, but that wouldn't do us any good. We would have to assign an OriginationPermit to a Permit field, and that won't work. In Java, interfaces can't inherit from classes. The most obvious solution is to create interfaces all the way down and turn the Permit field into an IPermit field. Figure 9.5 shows what this would look like.

Yuck. That is a ridiculous amount of work, and I don't particularly like how the code ends up. Interfaces are great for breaking dependencies, but when we get to the point that we have nearly a one-to-one relationship between classes and interfaces, the design gets cluttered. Don't get me wrong: If our backs are against the wall, it would be fine to move toward this design, but if there are other possibilities, we should explore them. Fortunately, there are.

![](img/2c3232c7e7bbc3c19011dd22ad42a873_156_1.png)

Figure 9.5 Permit hierarchy with extract interfaces.

Extract Interface (362) is just one way of breaking a dependency on a parameter. Sometimes it pays to ask why the dependency is bad. Sometimes creation is a pain. At other times, the parameter has a bad side effect. Maybe it talks to the file system or a database. At still other times, it just might take too long for its code to run. When we use Extract Interface (362), we can get past all of these issues, but we do it by brutally severing the connection to a class. If only pieces of a class are problems, we can take another approach and sever only the connection to them.

Let's look closer at the OriginationPermit class. We don't want to use it in a test because it silently accesses a database when we tell it to validate itself:

```java
public class OriginationPermit extends FacilityPermit
{
    ...
    public void validate() {
    // form connection to database
    // query for validation information
    // set the validation flag
    // close database
    ...
    }
}
```

We don't want to do this in a test: We have to make some fake entries in the database, and the DBA will get upset. We'd have to take him to lunch when he found out, and even then he'd still be upset. His job is hard enough as it is.

Another strategy that we can use is Subclass and Override Method (401). We can make a class called FakeOriginationPermit that supplies methods that make it easy to change the validation flag. Then, in subclasses, we can override the validate method and set the validation flag any way that we need to while we are testing the IndustrialFacility class. Here is a good first test:

```java
public void testHasPermits() {
class AlwaysValidPermit extends FakeOriginationPermit
{
public void validate() {
// set the validation flag
becomeValid();
};
};
Facility facility = new IndustrialFacility(Facility.MT_1, "b",
new AlwaysValidPermit());
assertTrue(facility.hasPermits());
}
```
