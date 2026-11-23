
```
return heard;
}

private int calculateRange()
{
    int min = Integer.MAX_VALUE;
    int max = Integer.MIN_VALUE;
    for (Integer val : frequencyHistory)
    {
        if (val >= max)
        {
            max = val;
        }

        if (val < min)
        {
            min = val;
        }
    }

    return max - min;
}
}
```

code snippet ConsistentFrequencyDetector.java

This section showed how to use AudioRecord to record raw audio data and some signal processing algorithms you can use to create improved versions of the clapper. The algorithms discussed were just a few of the available algorithms you can use to analyze recorded audio. With an understanding of how AudioRecord works, you can reuse the recording code discussed in this chapter to collect the audio data you need to implement other signal processing algorithms and detect other features within recorded audio.

## SUMMARY

This chapter described how to use the microphone as an audio sensor. It showed how to record audio using MediaRecorder and AudioRecord and described some utility classes. Using MediaRecorder, an app can analyze the maximum amplitude of recorded audio during a period of time. Using AudioRecord, an app can analyze the raw audio data and perform signal processing on it.

This chapter contained one potential application for audio processing: a clapper. It presented three different implementations: one that used MediaRecorder to detect high maximum amplitudes, one that used AudioRecord to detect sustained high amplitudes, and one that used AudioRecord to detect a consistent singing tone. These examples highlight how to use the APIs, utility classes, and some simple signal processing techniques.

Utilizing the microphone ends this part's discussion of how to sense augmented and non-augmented objects using the NFC scanner, camera, and microphone. With the right algorithms and API usage techniques, Android devices can readily detect objects that are meant to be detected, such as NFC tags and bar codes. Also, Android devices are powerful enough to recognize some visual and audio patterns, like an image of an Android logo or a singing tone, without the need to augment objects in the world with clues. Being able to detect these things is a powerful feature of Android!

The next, and final, part of this book tackles speech recognition. Like the sensors described in this part, speech recognition enhances the awareness of an app. It allows an app to discern a specific kind of information from audio recordings: spoken words.

## PART IV

## Speaking to Android

- CHAPTER 15: Designing a Speech-enabled App
- CHAPTER 16: Using Speech Recognition and Text-to-Speech APIs
- CHAPTER 17: Matching What Was Said
- CHAPTER 18: Executing Voice Actions
- CHAPTER 19: Implementing Speech Activation

## Designing a Speech-enabled App

### WHAT'S IN THIS CHAPTER?

- Understanding Android's speech capabilities
- Introducing the user interface screen flow
- Designing a voice user interface
- Soliciting feedback from users

People love using speech to command their phones for many reasons. One reason is that they sometimes prefer dictation rather than awkwardly typing text into a small keyboard. Another reason is that they need access to their devices while they are in the world. For example, they are pleased when they can be driving and still compose messages to send to their friends.

These reasons may seem anecdotal, but the proof is in the downloads. Some apps that use speech are popular. Google Voice Actions, for example, is an app that enables users to perform a wide variety of tasks from a single voice prompt. It has more than one million downloads.

The downloads do not come easy, however. Allowing users to speak to their devices is challenging to design and implement. Android supports speech input and output with APIs for speech recognition and Text-to-Speech (TTS). Using the APIs effectively is only part of the task. The other part is designing and implementing a complete voice user interface (VUI) with all its supporting components.

A VUI is a user interface that utilizes a user's speech as input, pre-recorded or synthesized speech for output, or both. A VUI consists of a set of voice actions, where each voice action allows the user to perform a certain task.

A well-designed and -implemented VUI minimizes the chance of speech recognition errors, has intuitive commands, and enables all users to gracefully command their devices even if errors occur. A poorly designed one contains obscure, hard-to-remember, and hard-to-recognize commands that cause numerous errors.

The ultimate goal of designing a VUI is to prevent users from becoming frustrated and helping them become expert users. This chapter shows you how.

Android provides APIs and user interface components to give you the building blocks you need to construct VUIs. Your design task is to assemble them into a VUI that helps the users accomplish certain tasks. First, you must decide what types of voice actions to include. You may decide to create one-way commands or more complicated back-and-forth conversations between the app and user, depending on how complex the task is. After you have chosen the voice actions, your next task is to design the spoken dialogue. This entails deciding what the user can say and how the device responds. Your design should consider how humans and machines process language. For humans, the design should take care to provide the right spoken cues, and for machines, the design should make sure that the app can easily understand what the human says. Finally, you can test your design using various techniques that help you refine your VUI based on how users react to it. Overall, you can use the suggestions in this chapter to design a tested, well-designed VUI that you can implement using the techniques in Chapters 17–19.

### KNOW YOUR TOOLS

Android has built-in APIs for speech recognition and TTS. The speech recognition API allows devices to collect audio from users and convert it to text. TTS allows the device to go in the reverse direction, converting text into audio. Speech recognition and TTS are available on most devices. Devices with limited functionality, like the Nook, or devices without Internet connectivity do not support one or both. In addition, the necessary language data is not pre-installed on all devices, and some could require configuration. Still, a developer can assume that a majority of devices support these APIs. To get speech recognition and TTS working on unsupported devices, developers must use third-party providers such as iSpeech (www.ispeech.org) or Nuance (www.nuance.com/for-partners/by-solution/mobile-developer-program/index.htm).

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_369_0.png)

FIGURE 15-1: Speech input dialog shown to the user while collecting speech

Following is a list of speech recognition features:

- It utilizes a remote server to process audio recorded by the device. This creates a small delay in the recognition and makes it require Internet access to function.
- Android's speech input dialog, shown in Figure 15-1, is the standard interface for collecting speech, but it is possible to customize the speech collection process.
- Android packages the recognition result into a List<String> of potential speech-to-text conversions with a confidence score attached to each. Chapter 17 describes how to interpret these conversions.

Following is a list of TTS features:

- Supports a limited set of languages.
- Each language has only one voice.
- Runs on the device without an Internet connection.
- Sometimes mispronounces words, but there is no way to change pronunciation. For example, currently it speaks “environment” with an emphasis on the “ron” part of the word. Fortunately, sometimes new releases of Android contain updates to the TTS functionality that improve pronunciation.

### TRY THIS

Try the Say the Magic Word button. Click the Speak button and attempt to say the magic word “tree.”

Say the Magic Word shows you how speech recognition and TTS can work together to create a simple app. It also highlights one limit of speech recognition: it is sometimes inaccurate.

In the Say the Magic Word screen, the user has to say the magic word “tree.” Figure 15-2 shows a successful attempt on the left and a failed attempt on the right. If the app fails to recognize the word, it will report what it thought the user said. In the failed attempt from Figure 15-2, the app thought the user said “three.” Does the magic word screen always understand you?

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_370_0.png)

Figure 15-2: The Say the Magic Word screens make the user say “tree.”

In summary, Android devices can understand what users say and reply back. Most devices have these capabilities. Chapter 16 describes the mechanics of using the APIs. The remainder of this chapter describes how to design VUIs, while taking these capabilities into account.
