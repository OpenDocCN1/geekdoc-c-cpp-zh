```
height)
{
   return GenerateMagicNumber(age, height) > 6000;
}
}
}
```

# # VB

```
Namespace ObfuscationSample
<System.Reflection.ObfuscationAttribute(ApplyToMembers:=True, Ex
- Public Class MathematicalGenius
Public Shared Function GenerateMagicNumber(ByVal age
As Integer, _
ByVal height
As Integer) As Integer
Return HiddenGenius.GenerateMagicNumber(age,
height)
End Function
Public Shared Function EvaluatePerson(ByVal age As
Integer, _
ByVal height
As Integer) As Boolean
Return HiddenGenius.EvaluatePerson(age, height)
End Function
End Class
<System.Reflection.ObfuscationAttribute(ApplyToMembers:=False, E
- Public Class HiddenGenius
Public Shared Function GenerateMagicNumber(ByVal age
As Integer, _
ByVal height
As Integer) As Integer
Return (age * height) + Today.DayOfWeek
End Function
<System.Reflection.ObfuscationAttribute(Exclude:=True)> _
Public Shared Function EvaluatePerson(ByVal age As
Integer, _
ByVal height
As Integer) As Boolean
```