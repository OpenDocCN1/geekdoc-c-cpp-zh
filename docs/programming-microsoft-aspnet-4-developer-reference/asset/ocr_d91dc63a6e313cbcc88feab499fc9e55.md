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