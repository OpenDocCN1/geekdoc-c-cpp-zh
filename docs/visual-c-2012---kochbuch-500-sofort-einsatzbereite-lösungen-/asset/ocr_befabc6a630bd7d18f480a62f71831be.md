```
FNewDisplay = " ";
    FOldDisplay = "################";
}
```

Die Eigenschaft Digits (Stellenanzahl festlegen):

```
public int Digits
{
    get
    {
        return FDigits;
    }
    set
    {
        FDigits = value;
        this.Width = FDigits * 14;
        this.Height = 28;
        Invalidate();
    }
}
```

Die Eigenschaft DisplayOn:

```
public bool DisplayOn
{
    get
    {
        return FOn;
    }
    set
    {
        FOn = value;
        if (FOn)
```

Hier wird ein mit Leerzeichen aufgefüllter String erzeugt:

```
FNewDisplay = String.Format("{0,10}", FValue);
    else
    {
        FNewDisplay = " ";
    }
    Invalidate();
}
```

Das Setzen des Anzeigewertes ist über die Eigenschaft Value möglich:

```
public int Value
{
    get
    {
        return FValue;
    }
    set
```