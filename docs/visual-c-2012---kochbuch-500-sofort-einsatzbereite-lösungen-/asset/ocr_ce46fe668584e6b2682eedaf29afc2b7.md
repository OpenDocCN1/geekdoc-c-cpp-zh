# Datentypen

C#- und VB-Datentypen werden durch die .NET-Klassenbibliothek vorgegeben.

| VB.NET-Datentyp | C#-Datentyp | .NET-CLR-Typ |
|---|---|---|
| Byte | hyte | System.Byte |
| SByte | sbyte | System.SByte |
| Short | short | System.Int16 |
| UShort | ushort | System.UInt16 |
| Integer | int | System.Int32 |
| UInteger | uint | System.UInt32 |
| Long | long | System.Int64 |
| ULong | ulong | System.UInt64 |
| Single | float | System.Single |
| Double | double | System.Double |
| Decimal | decimal | System.Decimal |
| Char | char | System.Char |
| Boolean | bool | System.Boolean |
| String | string | System.String |
| Object | object | System.Object |

# Operatoren

| VB | C# | VB | C# | VB | C# |
|---|---|---|---|---|---|
| = + - | = + - | And | & | = | == |
| * / | ++ -- | Or | | | < > | < > |
| \ | | Xor | ^ | <= >= | <= >= |
| Mod | % | AndAlso | && | <> | <> |
| ^ | | OrElse | || | | := |
| | | Not | ! | | |

# Verzweigungen

| VB | C# |
|---|---|
| If zensur = 1 Then | if (zensur == 1) |
| Label1.Text = "Sehr gut!" | label1.Text = "Sehr gut!"; |
| ElseIf zensur = 2 Then | else if (zensur == 2) |
| Label1.Text = "Gut!" | label1.Text = "Gut!"; |
| Elseif zensur = 3 | else if (zensur == 3) |
| | else |