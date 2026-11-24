# Defining the Navigation Workflow

Here's a possible implementation of the interface that represents the navigation workflow. The interface includes a method to navigate directly to a given view and another to navigate from the current view to the next:

```
public interface INavigationWorkflow
{
    void Goto(String view);
    void NextViewFrom(String currentView);
}
```

The Navigator class wraps an object that implements this interface and exposes a façade to the presenter:

```
public static class Navigator
{
    private static INavigationWorkflow _navigationWorkflow;
    private static Object _navigationArgument;

    public static void Attach(INavigationWorkflow workflow)
    {
        if (workflow != null)
            _navigationWorkflow = workflow;
    }

    public static Object Argument
    {
        get { return _navigationArgument; }
    }

    public static void Goto(String view)
    {
        if (_navigationWorkflow != null)
            _navigationWorkflow.Goto(view);
    }

    public static void Goto(String view, Object argument)
    {
        if (_navigationWorkflow != null)
        {
            _navigationArgument = argument;
            Navigator.Goto(view);
        }
    }

    public static void NextViewFrom(String currentView)
    {
        if (_navigationWorkflow != null)
            _navigationWorkflow.NextViewFrom(currentView);
    }
}
```