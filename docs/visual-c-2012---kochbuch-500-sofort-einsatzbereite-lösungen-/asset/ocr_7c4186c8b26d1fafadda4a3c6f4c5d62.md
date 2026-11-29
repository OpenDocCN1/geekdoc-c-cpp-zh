# R174 Einen Timer programmieren

WPF-Programmierer kennen ihn bereits, der “neue” Timer heißt DispatcherTimer und muss mit einigen Zeilen C#-Code in Bewegung gesetzt werden¹.

Wir wollen einen Fortschrittsbalken anzeigen, der im Sekundentakt aktualisiert wird. Ist das Maximum von 60 Sekunden erreicht, beendet sich die App.

# Oberfläche

Uns genügt eine einfache App, fügen Sie der Startseite folgenden Code hinzu, um einen Progress-Bar sowie zwei Schaltflächen anzuzeigen:

```
...
<StackPanel Margin="120,50,50,80" Name="MainStack">
<ProgressBar Name="ProgressBar1" Maximum="60" Height="40"/>
<StackPanel Orientation="Horizontal" Margin="50" HorizontalAlignment="Center">
<Button Click="Button_Click_1"?Start/Button>
<Button Click="Button_Click_3"?Stop/Button>
</StackPanel>
</StackPanel>
...
```

# Quelltext

In der Startseite nehmen Sie die folgenden Erweiterungen vor:

```
public sealed partial class BasicPagel : Timer_Bsp.Common.LayoutAwarePage
{
}
```

Unsere zentrale DispatcherTimer-Instanz:

```
DispatcherTimer tim = new DispatcherTimer();
```

```
public BasicPagel()
{
this.InitializeComponent();
}
```

Wir weisen einen Ereignishandler für das Tick-Ereignis zu:

```
tim.Tick += tim_Tick;
```

Zusätzlich muss noch das Timer-Intervall festgelegt werden, am einfachsten geht es so (im Beispiel eine Sekunde):

```
tim.Interval = new TimeSpan(0, 0, 1);
}
```