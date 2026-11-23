Table 14-1 shows the different implementations of a clapper in this chapter. The clapper and loud noise clappers perform in a similar way to the original clapper: the user triggers them by making a loud sound. The singing clapper improves the loud noise clapper by triggering only if it hears a consistent frequency, such as one that a user might make while singing. By responding only to a consistent frequency, the improved clapper ignores unwanted triggering from sounds such as dogs barking, fireworks going off, and other loud noises.

![](bbox=[0.58, 0.08, 0.95, 0.3])

**FIGURE 14-1:** A clapper plugs into the wall and controls turning on and off an electrical socket.

The clapper implementations show how to use MediaRecorder and AudioRecord and describe signal processing techniques to estimate a signal’s volume and frequency.

# TABLE 14-1: Different Implementations of a Clapper

| NAME | HOW | TRIGGER | DETECT WHEN |
| :--- | :--- | :--- | :--- |
| Clapper | MediaRecorder | Clap hands | High maximum amplitude |
| Loud Noise | AudioRecord | Clap hands | Sustained high amplitude. |
| Singing | AudioRecord | Singing "oooooo" | Consistent frequency such as what a person might produce by singing the same tone. Won't be triggered by claps, door slams, dogs barking, or people talking. |

**TRY THIS**

You can try the three clappers by accessing the “Clapper” button within the book’s app. The app enables you to try each clapper, view logging output, and use some provided sound samples to experiment.

# USING MEDIARECORDER TO ANALYZE MAXIMUM AMPLITUDE

Of the two ways to collect audio information from Android, MediaRecorder is the most limited and the simplest, yet it is also quite robust. The MediaRecorder handles many of the recording details, such as acquiring audio data and calculating maximum amplitude, and hence makes it easy to use.

Maximum amplitude is quite useful for detecting patterns within an audio recording. To access it, an app calls MediaRecorder.getMaxAmplitude(), which returns its value since the last call to it.