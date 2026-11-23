After you save the XIB in Interface Builder and return to MonoDevelop, the `designer.cs` file contains two partial class definitions: `MyTableViewController` should have a `cell` property, and `MyTableCellView` has the four labels. The `designer.cs` should never be edited; however, notice that MonoTouch adds the following helpful comments on each class:

```
// Base type probably should be MonoTouch.UIKit.UIViewController or subclass
[MonoTouch.Foundation.Register("*MyTableViewController*")]
public partial class MyTableViewController {
```

and

```
// Base type probably should be MonoTouch.UIKit.UITableViewCell or subclass
[MonoTouch.Foundation.Register("*MyTableViewCell*")]
public partial class MyTableViewCell {
```

These generated comments provide guidance for how to complete the class definitions. Listing 6-3 shows the code you need to complete the partial classes, by inheriting from `UITableViewController` and `UITableViewCell`, respectively. You also need to add four public properties for the privately defined outlets and two constructors required to load the `MyTableViewCell` from an XIB (most importantly they call the base constructor).

# LISTING 6-3: Tables04.MyTableViewCell.xib.cs

```
public partial class MyTableViewCell : UITableViewCell
{
    // The IntPtr and NSCoder constructors are required for controllers that need
    // to be able to be created from a xib rather than from managed code
    public MyTableViewCell (IntPtr handle) : base(handle)
    {
        Initialize ();
    }
    [Export("initWithCoder:")]
    public MyTableViewCell (NSCoder coder) : base(coder)
    {
        Initialize ();
    }
    void Initialize ()
    {
    }
    public string ElementNumber
    {
        get { return Name.Text; }
        set { Name.Text = value; }
    }
    #region Other properties: ElementSymbol, ElementNumber, ElementFamily
}
```

Only a few minor changes are required in `Main.cs` to complete the implementation. The AppDelegate requires a field for the `UITableViewController` that has been “created” through Interface Builder

```
MyTableViewController myTVC = new MyTableViewController();
```