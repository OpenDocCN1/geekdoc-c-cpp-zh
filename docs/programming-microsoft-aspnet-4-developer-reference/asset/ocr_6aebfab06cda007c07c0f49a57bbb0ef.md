The GaugeBar control needs to expose a read-only property of type GaugeBarDataItem. You can use any name for this variable—I'm using DataItem here. More important than the name of the property is its implementation. Take a look at the following code:

```
```
private GaugeBarDataItem _dataItem;

...

private GaugeBarDataItem DataItem
{
    get
    {
        if (_dataItem == null)
        {
            _dataItem = new GaugeBarDataItem();
            if (base.IsTrackingViewState)
            {
                _dataItem.TrackViewState();
            }
        }
        return _dataItem;
    }
}
```
```

Unlike other control properties that are persisted directly in the ViewState collection object, the DataItem property uses a private member (_dataItem) to persist its value. A private member, though, is not persistent and doesn't survive postbacks. For this reason, in the get accessor of the property you need to check _dataItem for nullness and create a new instance if it is null.

The code contained in the get accessor of a property runs whenever that property is invoked. As you'll see in a moment, the preceding code ensures that no access to DataItem results in a null object exception and that the state of the object is restored correctly after each postback.

# Data Item and View State

Most of the control properties we've considered thus far use the ViewState container to persist the values. Why should we not store DataItem or style properties in the same way? Is there anything wrong with the following code?

```
```
// NB: for this code to work, GaugeBarDataItem must be
// a serializable type
public virtual GaugeBarDataItem DataItem
{
    get
    {
        var o = ViewState["DataItem"] as GaugeBarDataItem;
        return o ?? new GaugeBarDataItem();
    }
    set { ViewState["DataItem"] = value; }
}
```
```