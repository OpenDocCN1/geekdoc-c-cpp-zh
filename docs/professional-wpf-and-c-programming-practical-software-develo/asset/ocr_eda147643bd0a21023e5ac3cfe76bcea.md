![](bbox=[0.22, 0.1, 0.81, 0.38])

Notice a few thing interesting in above example is the image for advertising display on window.

# Image for advertising – C# Code

```
void Window_Loaded (object sender, RoutedEventArgs e)
{
    string path = @"\wpf.jpg";
    //Initializes BitmapImage object and bind image via specific path
    BitmapImage bitmap = new BitmapImage ();
    bitmap.BeginInit ();
    bitmap.UriSource = new
        Uri (path, UriKind.RelativeOrAbsolute);
    bitmap.EndInit ();
    Adv.Source = bitmap;
}
```

Please ensure this image file is selected Resource in Build Action as follows.