```
Der Ereignishandler:
void tim_Tick(object sender, object e)
{
}
ProgressBar aktualisieren und gegebenenfalls die App beenden:
ProgressBar1.Value += 1;
if (ProgressBar1.Value == ProgressBar1.Maximum)
{
tim.Stop();
Application.Current.Exit();
}
}
Timer starten:
private void Button_Click_2(object sender, RoutedEventArgs e)
{
tim.Start();
}
Timer stoppen:
private void Button_Click_3(object sender, RoutedEventArgs e)
{
tim.Stop();
}
}
```

# Test

Nach dem Programmstart klicken Sie einfach auf Start und warten 60 Sekunden, bis sich die App beendet.

![](bbox=[0.113, 0.659, 0.882, 0.829])