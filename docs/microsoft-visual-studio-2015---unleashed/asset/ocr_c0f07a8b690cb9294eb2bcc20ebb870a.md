```
/// <summary>
/// Update the GrandTotal and PerPartyGrandTotal properties based on
/// changes to either subtotal or tip percent.
/// </summary>
private void ComputeGrandTotals()
{
    _grandTotal = _subTotal + (_subTotal * _tipPercent);
    _grandTotal = Math.Round(_grandTotal, 2);
    _perPartyGrandTotal = _grandTotal / _parties;
    _perPartyGrandTotal = Math.Round(_perPartyGrandTotal, 2);

    NotifyPropertyChanged("GrandTotal");
    NotifyPropertyChanged("PerPartyGrandTotal");
}
```