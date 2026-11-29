# Funktionen, Prozeduren, Methoden

| VB | C# |
|---|---|
| Function Kugel(ByVal ra As Double, _
    ByVal sg As Double) As Double
    Dim vol As Double = _
    4 / 3 * Math.PI * Math.Pow(ra, 3)
    Return sg * vol
End Function |
| double Kugel(double ra, double sg)
{
    double vol =
    4 / 3.0 * Math.PI * Math.Pow(ra, 3);
    return(sg * vol);
} |
| Sub Kugel(ByVal ra As Double, _
    ByVal sg As Double)
    Dim vol As Double =
    4 / 3 * Math.PI * Math.Pow(ra, 3)
    gew = sg * vol
End Sub |
| void Kugel(double ra, double sg)
{
    double vol =
    4 / 3F * Math.PI * Math.Pow(ra, 3);
    gew = sg * vol;
} |
| Declare Function GetDC Lib "user32" _
    Alias "GetDC" (ByVal hWnd As Integer) _
    As Integer
...
Dim dc As Integer = GetDC(0) |
| [DllImport("user32.2.dll")]
    static extern int GetDC(int hWnd);
...
int dc = GetDC(0); |

+   VB unterscheidet zwischen Funktionen und Prozeduren, C# kennt nur noch Methoden mit und ohne (_void_) Rückgabewert.

+   In C# wird beim Aufruf einer Methode grundsätzlich die Argumentliste geklammert, auch wenn sie leer ist:

```
textBox1.Text = euro.ToString();
```

# Klassendefinition

| VB | C# |
|---|---|
| Public Class CKunde
    Public Shared Const mwst As Double = 0.19
    Private _anrede, _name As String
    Public Sub New(ByVal anr As String, _
        ByVal nam As String)
        _anrede = anr; _name = nam
    End Sub
    Public Property name() As String
        Get
        Return _name |
| public class CKunde
{
    public static const double mwst = 0.19;
    private string _anrede, _name;
    public CKunde(string anr, string nam)
    {
        _anrede = anr; _name = nam;
    }
    public string name
    {
        get |