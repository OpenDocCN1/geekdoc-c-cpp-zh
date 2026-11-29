```
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="400"
<StackPanel>
<StackPanel Orientation="Horizontal">
<Button Content="START" Name="button1" Width="100" Click="button1_Click" />
<Button Content="STOP" Name="button2" Width="100" Click="button2_Click" />
<Button Content="Screenshot" Name="button3" Width="100" Click="button3_Click" />
<Button Content="Print" Name="button4" Width="100" Click="button4_Click" />
Visibility="Collapsed"/>
</StackPanel>
<Rectangle Name="rectangle1" Fill="LightGray" Width="640" Height="480"/>
</StackPanel>
</StackControl>
```

Im Wesentlichen besteht unsere Anwendung aus einer Reihe von Schaltflächen, deren Bedeutung Sie aus der Beschreibung entnehmen können, sowie einem Rectangle-Control, in dem wir das aktuelle Bild der Webcam kontinuierlich anzeigen.

Den Button4 zeigen wir erst an, wenn auch ein Screenshot erzeugt worden ist.

# Quelltext

```
using System.Windows.Shapes;
using System.Windows.Printing;
...
public partial class MainPage: UserControl
{
```

Einige zentrale Objekte erzeugen:

```
CaptureSource webcam = null;
ImageBrush img = new ImageBrush();
PrintDocument pd = new PrintDocument();
```

Webcam ist unser wichtigstes Objekt, dieses dient der Steuerung der Webcam. Im ImageBrush img werden wir den Screenshot zwischenspeichern, bevor dieser gedruckt wird. Das PrintDocument pd ermöglicht uns den Zugriff auf das Drucker-Objekt.

Windows Forms-Programmierer erwartet hier nicht viel neues, über das PrintPage-Ereignis können Sie eine oder auch mehrere Seiten generieren. Im Unterschied zur GDI+-Ausgabe werden diesmal aber keine Zeichenoperationen auf dem Drucker ausgeführt, sondern es werden, wie auch bei WPF-Formularen, entsprechend geschachtelte Elemente den einzelnen Seiten zugewiesen.

Zunächst noch den Eventhandler für PrintPage zuweisen:

```
public MainPage()
{
    InitializeComponent();
```