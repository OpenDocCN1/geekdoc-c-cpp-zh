At first this might seem like asking for trouble because it causes recursive property changes and recursive calls to OnPropertyChanged. But that doesn't happen because the set accessors do nothing if the property is not actually changing, so this should be safe.

But it's actually flawed. Suppose the Color property is currently the RGB value (0, 0, 0) and it's set to value (255, 128, 0). When the Red property is set to 255 in the code, a PropertyChanged event is fired, but now Color (and color) is set to (255, 0, 0), so the code here continues with Green and Blue being set to the new color values of 0.

This version works OK, however, even though it causes a flurry of PropertyChanged events:

```
public Color Color
{
    set
    {
        if (color != value)
        {
            color = value;
            OnPropertyChanged("Color");
            this.Red = value.R;
            this.Green = value.G;
            this.Blue = value.B;
        }
    }
    get
    {
        return color;
    }
}
```

I'll make the set accessor of Color property public in the next version of the program.

# Deriving from BindableBase

You might have concluded from the RgbViewModel code that implementing INotifyPropertyChanged is a bit of a hassle, and that's true. To make it somewhat easier, Visual Studio creates a BindableBase class in the Common folder of your projects. (Don't confuse this class with the Binding class from which Binding derives.)

The BindableBase class is defined in a namespace that consists of the project name followed by a period and the word Common. Stripped of comments and attributes, here's what it looks like:

```
public abstract class BindableBase : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected bool SetProperty<T>(ref T storage, T value,
        [CallerMemberName] String propertyName = null)
```