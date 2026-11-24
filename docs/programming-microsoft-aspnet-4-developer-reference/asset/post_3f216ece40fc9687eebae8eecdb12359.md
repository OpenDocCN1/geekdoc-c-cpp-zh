
public static void NextViewFrom(String currentView, Object argument)
{
    if (_navigationWorkflow != null)
    {
        _navigationArgument = argument;
        Navigator.NextViewFrom(CurrentView, argument);
    }
}
}

The Navigator class is a little more than just a wrapper for the interface. The class features an Argument property through which the presenter can specify data to be passed to the view. How navigation is implemented and how data is passed depends on the actual implementation of the navigation workflow.

## Navigating Within a Web Forms Site

In Web Forms, navigation between pages can be achieved through a redirect. The workflow interface allows you to assign a name to a view (possibly, but not necessarily, the name of the page), which is then resolved with a redirect to a given URL. Here's an example:

```
public class SiteNavigationWorkflow : INavigationWorkflow
{
    public void Goto(String view)
    {
        switch (view)
        {
            case "home":
                HttpContext.Current.Response.Redirect("/default.aspx");
                break;
            case "test":
                HttpContext.Current.Response.Redirect(
                    HttpUtility.UrlEncode(String.Format("/test.aspx?x={0}",
                    Navigator.Argument)));
                break;
        }
    }

    public void NextViewFrom(String currentView)
    {
        switch (currentView)
        {
            case "home":
            // Calculate next view using logic
                break;
        }
    }
}
```

As an example, let's have a look at a possible implementation of the same interface for a Windows Forms application:

```
public class AppNavigationWorkflow : INavigationWorkflow
{
    private Form _fooForm;
    private readonly Form _defaultView;

    public AppNavigationWorkflow(Form main)
    {
        _defaultView = main;
    }

    public void Goto(string view)
    {
        switch (view)
        {
            case "home":
                if (_fooForm != null && !_fooForm.IsDisposed)
                {
                    _fooForm.Close();
                    _fooForm = null;
                }
                break;
            case "foo":
                if (_fooForm == null || _fooForm.IsDisposed)
                {
                    _fooForm = new FooForm();
                    _fooForm.Owner = _defaultView;
                }
                _fooForm.ShowDialog();
                break;
        }
    }

    public void NextViewFrom(string currentView)
    {
        switch (currentView)
        {
            case "home":
                // Calculate next view using logic
                break;
        }
    }
}
```

As you can see, in Windows you might have a radically different approach to navigation, which basically consists of displaying and hiding dialog boxes and windows. Still, from the presenter's standpoint, all you need to do is invoke the same Goto method:

```
// From presenter's code
public void Redirect()
{
    Navigator.Goto("test", "test value");
}
```

In ASP.NET, it produces the view shown in Figure 15-10.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_658_0.png)

FIGURE 15-10 Navigating to a specific page.

Finally, let’s see how you can attach a platform-specific workflow to the presentation layer. The binding takes place at the application startup—for example, in global.asax:

```
```csharp
void Application_Start(Object sender, EventArgs e)
{
    var simpleWorkflow = new SiteNavigationWorkflow();
    Navigator.Attach(simpleWorkflow);
}
```
```

The use of the term “workflow” here is not coincidental. The method Goto in INavigationWorkflow allows you to reach a specific URL; the method NextViewFrom, which can be implemented just by using a workflow based on the current view, determines what comes next.

## Testability in Web Forms with MVP

For many years, developers in the .NET space didn’t pay much attention to emerging patterns and practices. The deep application of the RAD paradigm led to a focus on tools and techniques to do it faster, rather than doing it right the first time. Debugging always prevailed over unit testing as the major technique to help check whether your development efforts were on track.

Web Forms has a number of merits, but it certainly doesn’t stand out for the aid it provides with regard to testability. However, using the MVP pattern makes the most relevant part of your Web Forms code—for example, the presenter—far easier to test, and especially unit-test.

### Writing Testable Code

If you look at the functionality, there’s nearly no difference at all between testable-code-that-works and untestable-code-that-works. So where’s the benefit of testing? Essentially, it lies in what might happen after you deploy your code to production. The customer might come back and ask you to make changes or implement new features. Or, worse yet, an unexpected bug might show up. In all these cases, you need to put your hands on the code to update it. Your goal is updating what has to be updated without breaking anything else. How do you prove that you didn’t break any existing features?

A well-written set of unit tests can give you the measure of how good your software is now compared to the stage before. If your software still passes all the tests after the updates, well, there’s a great chance that untouched features are still effective.

### Aspects of Testable Code

The beauty of tests is in the speed at which you can check whether your changes caused regression. At its core, a test is a program that invokes a software module that passes edge values to prove whether or not a particular behavior is working correctly. Note that not all code is inherently testable.

You have to keep three fundamental aspects in mind when writing a test: visibility, control, and simplicity.

Visibility indicates the degree at which the code under test allows you to observe changes in the state of the code. If changes are not observable, how can you determine whether the code works or fails?

Control indicates the degree at which the behavior of code under test can be influenced by external input. To be effective, a test must pass in selected input values. If input is hard-coded, running an effective test is much harder.

Finally, simplicity is an aspect of code that is never out of place. The simpler the code is, the simpler it is to test and the more reliable any results will be.

### Unit Testing

Unit testing verifies that individual units of code are working properly according to their software contract. A unit is the smallest part of an application that is testable—typically, a method.

Unit testing consists of writing and running a small program (referred to as a test harness) that instantiates classes and invokes methods in an automatic way. In the end, running a battery of tests is much like compiling. You click a button, you run the test harness and, at the end of it, you know what went wrong, if anything.

### Test-Driven Development

You can write tests at any time—before or after the method you intend to test. This is mostly a matter of preference and methodology. It can become a religious matter sometimes, but frankly nobody can claim that one approach or the other is absolutely and objectively better.

Test-driven development (TDD) is a methodology that naturally gets you to think about the expected interface and behavior of methods well before you actually start writing the code. TDD is an approach that might appear radical at first and that certainly takes time to fully digest. However, its goal is quite simple in the end: help to quickly write clean code that works.

In the traditional approach to coding, you develop a method according to the idea you have of the features the method must support. You start with a relatively simple body, and then you increase its capabilities until you reach the original goal. Along the way, you use the debugger to see how things are going and whether data is being moved around correctly. When you’ve determined that all is OK, if you’re a scrupulous developer you consider writing a bunch of unit tests to verify the behavior of the method from a few other angles to make it easier to catch regression failures later.

If you proceed this way, you eventually decide that tests are way too boring and hard to write and don’t really give you any concrete benefits. It’s your code, after all, and it works. A test won’t make the code richer and more appealing to users. So you just stop writing tests!

When the complexity of the code rises above a certain threshold, the debugger alone is no longer sufficient for testing and needs to be backed by some good unit tests. You can write unit tests before you code (as TDD suggests) or after you’re done. It doesn’t really matter when you do it, as long as you come up with an exhaustive set of tests. TDD is considered an effective methodology to achieve just this result. Some small changes in the Visual Studio 2010 refactoring tools and the Test project template also make it worth a try for Web Forms developers.
