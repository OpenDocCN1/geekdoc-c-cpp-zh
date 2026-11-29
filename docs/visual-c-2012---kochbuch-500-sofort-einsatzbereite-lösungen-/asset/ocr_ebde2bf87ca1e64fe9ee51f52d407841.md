# Klasse CStudent

Fügen Sie zum Projekt eine Klasse CStudent hinzu:

```
class CStudent
{
    public int Nummer { get; set; }
    public string Vorname { get; set; }
    public string Nachname { get; set; }

    public CStudent(int numm, string vor, string nach)
    {
        Nummer = numm;
        Vorname = vor;
        Nachname = nach;
    }
}
```

Überschreiben der ToString-Methode für die spätere Datenbindung (Anzeige):

```
public override string ToString()
{
    return Nummer.ToString() + ", " + Nachname + ", " + Vorname;
}
```

# MainWindow.xaml.cs

Im Codebehind erzeugen Sie zunächst eine Studentenliste und initialisieren diese mit einigen Einträgen:

```
private CStudent[] getStudentenliste()
{
    var studenten = new CStudent[]
    {
        new CStudent(82495, "Horst", "Borchert"),
        new CStudent(20935, "Gerlinde", "Gräfe"),
        new CStudent(79274, "Martha", "Mittag"),
        new CStudent(79284, "Emil", "Schmidt"),
        new CStudent(92884, "Max", "Pressmann"),
        new CStudent(92884, "Heinz", "Hämmer")
    };
    return studenten;
}
```

Die Ausführung (verzögert):

```
private void Button_Click_2(object sender, RoutedEventArgs e)
{
    var students = getStudenten();
```