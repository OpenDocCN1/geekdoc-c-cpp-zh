```
partial void OnIdChanging(int value);
partial void OnIdChanged();

[EdmScalarPropertyAttribute(EntityKeyProperty = false, IsNullable = false)]
[DataMemberAttribute()]
public string Title
{
    get
    {
        return _Title;
    }
    set
    {
        OnTitleChanging(value);
        ReportPropertyChanging("Title");
        _Title = StructuralObject.SetValidValue(value, false);
        ReportPropertyChanged("Title");
        OnTitleChanged();
    }
}
private string _Title;
partial void OnTitleChanging(string value);
partial void OnTitleChanged();

[EdmScalarPropertyAttribute(EntityKeyProperty = false, IsNullable = false)]
[DataMemberAttribute()]
public string Publishers
{
    get
    {
        return _Publisher;
    }
    set
    {
        OnPublishersChanging(value);
        ReportPropertyChanging("Publisher");
        _Publisher = StructuralObject.SetValidValue(value, false);
        ReportPropertyChanged("Publisher");
        OnPublishersChanged();
    }
}
private string _Publisher;
partial void OnPublisherChanging(string value);
partial void OnPublisherChanged();

[EdmScalarPropertyAttribute(EntityKeyProperty = false, IsNullable = true)]
[DataMemberAttribute()]
public string Isbn
{
    get
    {
        return _Isbn;
    }
    set
    {
        OnIsbnChanging(value);
        ReportPropertyChanging("Isbn");
        _Isbn = StructuralObject.SetValidValue(value, true);
        ReportPropertyChanged("Isbn");
        OnIsbnChanged();
    }
}
private string _Isbn;
```