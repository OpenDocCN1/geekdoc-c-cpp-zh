```
function CheckXmlAttr (aField: TRttiField;
  var strTag: string): Boolean;
var
  attrib: TCustomAttribute;
begin
  Result := False;
  for attr in aField.GetAttributes do
    if attr is XmlAttribute then
    begin
      strTag := XmlAttribute(attr).TagName;
      if strTag = '' then // default value
        strTag := aField.Name;
      Exit (True);
    end;
  end;
end;
```

Fields without the XML attribute are ignored and the tag used in the XML output is customizable. To demonstrate this, the program has the following classes (this time I've omitted the published properties from the listing, as they are not relevant):

```
type
  TAttrPerson = class
  private
    [Xml ('Name')]
    FName: string;
    [Xml]
    FCountry: string;
    ...
  TAttrCompany = class
  private
    [Xml ('CompanyName')]
    FName: string;
    [Xml ('Country')]
    FCountry: string;
    FId: string; // omitted
    [Xml ('TheBoss')]
    FPerson: TAttrPerson;
    ...
```

With these declarations, the XML output will look like the following (notice the tag name, the fact the ID is omitted, and the (bad looking) default name for the FCountry field):

```
<company>
  <CompanyName>ACME Inc.</CompanyName>
  <Country>Worldwide</Country>
  <TheBoss>
    <Name>Wiley/Name>
    <FCountry>Desert/FCountry>
  </TheBoss>
</company>
```