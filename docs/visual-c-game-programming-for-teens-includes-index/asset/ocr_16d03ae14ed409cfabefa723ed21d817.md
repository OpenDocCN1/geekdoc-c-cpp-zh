These system sound objects can be played directly in code using the Play() method with no other loading or preparation needed.

# The Audio Playback Demo Program

The Audio Playback demo program demonstrates how to load audio files into memory and play them using System.Media.SoundPlayer, as well as how to play the built-in system sounds. To demonstrate how sounds are automatically mixed, the program actually loads up another sound file as well. There are several buttons on the form; each plays one of the sound clips. There is not much to this program other than the simple form. There are ten buttons to the form, simply called button1, button2, etc., as shown in Figure 5.4.

```
using System;
using System.Media;
using System.Reflection;
using System.IO;
using System.Windows.Forms;

namespace Audio_Playback_Demo
{
    public partial class Form1 : Form
    {
        System.Media.SoundPlayer[] audio;

        public SoundPlayer LoadSoundFile(string filename)
        {
```

![](bbox=[0.106, 0.652, 0.353, 0.832])

Figure 5.4
The Audio demo program demonstrates how to play audio files.