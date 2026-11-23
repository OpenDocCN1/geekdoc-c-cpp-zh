```
```xml
<SoundPlayerAction x:Name="SoundPlayer2"/>
</EventTrigger.Actions>
</EventTrigger>
</Button.Triggers>
</Button>
```
```

> Note: You can see full description of SoundPlayer class in project name is WpfAppAudio and reference at https://docs.microsoft.com/en-us/dotnet/api/system.media.soundplayer?view=netframework-4.8

Let's look at examples of how we can implement the C# code for this class.

# clickSound_Click event handler – C# Code

```
```csharp
void clickSound_Click (object sender, RoutedEventArgs e)
{
    // Get project path and combine audio file name
    string path = "Audio/Alex.Khang.wav";
    // Assign audio name to Source property of SoundPlayerAction oject
    SoundPlayer1.Source = new Uri
    (path, UriKind.RelativeOrAbsolute);
}
```
```

```
```csharp
void playSound_Click (object sender, RoutedEventArgs e)
{
    // Get project path and combine audio file name
    string path = "Audio/Kawai-K3-Violin-C6.wav";
    // Assign audio name to Source property of SoundPlayerAction oject
    SoundPlayer2.Source = new Uri
    (path, UriKind.RelativeOrAbsolute);
}
```
```

Please make sure this audio files are selected Copy always in Copy to Output Directory as follows.