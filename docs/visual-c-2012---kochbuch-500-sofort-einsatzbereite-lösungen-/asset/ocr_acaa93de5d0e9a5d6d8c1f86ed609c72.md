# # R41 Arrays per LINQ mit Zufallszahlen füllen

Mit diesem einfachen Trick können Sie eine Zufallsfolge der Länge N generieren:

```
Random rand = new Random();
var randomSeq = Enumerable.Repeat(0, N).Select(i => rand.Next());
```

# ## Oberfläche

Zum Testen öffnen Sie eine neue WPF-Anwendung und erweitern das Formular wie folgt:

```
<Window x:Class="WpfApplication1.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="Zufallszahlen" Height="350" Width="525">
    <Grid>
    <ListBox Name="ListBox1" ItemsSource="{Binding}"/>
    </Grid>
</Window>
```

# ## Quellcode (MainWindow.xaml.cs)

Ergänzen Sie den Konstruktor-Code wie folgt:

```
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }
}
```

Wir wollen eine Zufallsfolge im Bereich zwischen 0 ... 999 erzeugen:

```
Random rand = new Random();
var randomSeq = Enumerable.Range(0, 1000).Select(i => rand.Next(0, 1000));
```

Dank der verzögerten Ausführung von LINQ-Abfragen wird diese Zufallssequenz nicht sofort berechnet und im Array abgelegt, sondern erst beim Iterieren über die Sequenz, d.h. bei der Anzeige:

```
ListBox1.DataContext = randomSeq;
```