```
[global :: System.Data.Linq.Mapping.ColumnAttribute(Storage = "_PurchaseOrderID",
AutoSync = AutoSync.OnInsert, DbType = "Int NOT NULL IDENTITY", IsPrimaryKey = true,
IsDbGenerated = true)]
public int PurchaseOrderID
{
    get
    {
        return this._PurchaseOrderID;
    }
    set
    {
        if ((this._PurchaseOrderID != value))
        {
            this.OnPurchaseOrderIDChanging(value);
            this.SendPropertyChanging();
            this._PurchaseOrderID = value;
            this.SendPropertyChanged("PurchaseOrderID");
            this.OnPurchaseOrderIDChanged();
        }
    }
}
```