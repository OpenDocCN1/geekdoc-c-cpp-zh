Bereich die Grenzen mit einschließt, können Sie über die Attribute MinType/MaxType (Inclusive, Exclusive, None) festlegen.

# BEISPIEL: Filtern mit Bereich

Verwenden Sie in diesem Fall einen RangeExpression:

```
```
<asp:QueryExtender ID="QueryExtender1" TargetControlID="EntityDataSource1" runat="server">
<asp:SearchExpression DataFields="ProductName" SearchType="StartsWith">
<asp:ControlParameter ControlID="TextBox1" />
</asp:SearchExpression>
</asp:QueryExtender>
```
```

Bestimmen Sie zunächst das Datenfeld (DataField) sowie die Bereichsgrenzen (MinTyp, Max-Type):

```
```
<asp:RangeExpression DataField="UnitPrice" MinType="Inclusive" MaxType="Inclusive">
```
```

Hier werden die Werte zweier TextBoxen für Min und Max verwendet:

```
```
<asp:ControlParameter ControlID="TextBox2" />
<asp:ControlParameter ControlID="TextBox3" />
</asp:RangeExpression>
</asp:QueryExtender>
```
```

Möchten Sie nach Eigenschaften filtern, bietet sich ein PropertyExpression an, wie es das folgende Beispiel zeigt:

# BEISPIEL: Filtern nach Eigenschaft

In Abhängigkeit von der CheckBox1 sollen nur Produkte angezeigt werden, die die Option "discontinued" haben:

```
```
<asp:QueryExtender ID="QueryExtender1" TargetControlID="EntityDataSource1" runat="server">
<asp:PropertyExpression>
<asp:ControlParameter Name="Discontinued" ControlID="CheckBox1" />
</asp:PropertyExpression>
</asp:QueryExtender>
```
```

Last, but not least, können Sie auch Ihre C#-Kentnisse einbringen, indem Sie eine eigene Filter-Methode definieren, die Sie per CustomExpression einbinden:

# BEISPIE: Filtern mit Ereignis

Hier verweisen Sie auf die C#-Methode:

```
```
<asp:CustomExpression OnQuerying="MeinFilter" />
```
```

Der C#-Code:

```
```
...
```
```