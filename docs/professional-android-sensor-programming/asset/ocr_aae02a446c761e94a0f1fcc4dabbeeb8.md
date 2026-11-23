This approach has some drawbacks, however. First, the Intent-based process involves two asynchronous processes. It must wait for the Intent to finish and then wait for the TextToSpeech to initialize. This increases the procedure’s complexity. Second, it requires an Activity and handling an onActivityResult(), which makes it awkward to separate out the functionality into a separate class. Finally, the Intent-based process needs a Locale to set its language. Because it already needs a Locale, it might as well use the Locale-based initialization instead of dealing with voice strings.

# Using the ACTION_CHECK_TTS_DATA Action to Gather TTS Engine Information

In addition to checking for language data, ACTION_CHECK_TTS_DATA returns additional information about the TTS engine via various extras. The information is useful for debugging a TTS engine and for learning what languages a device supports. The results may be different depending on the implementation. The Android documentation only specifies the format of EXTRA_AVAILABLE_VOICES and EXTRA_UNAVAILABLE_VOICES; the others are left for the TTS engine to decide.

Table 16-1 summarizes the output types and shows some possible results for the default TTS engine installed on Android.

# TABLE 16-1: Extra information provided with ACTION_CHECK_DATA for the default TTS engine

| RETURN | MEANING | EXAMPLE OUTPUT |
| :--- | :--- | :--- |
| EXTRA_AVAILABLE_VOICES | Voices installed on the device formatted as lang-country-variant where country and variant are optional. | eng-USA, spa-ESP, eng-USA-FEMALE |
| EXTRA_UNAVAILABLE_VOICES | Voices not supported by the device. | deu-DEU, eng-GBR, fra-FRA, ita-ITA |
| EXTRA_VOICE_DATA_ROOT_DIRECTORY | The voice data location. | /mnt/sdcard/vox |
| EXTRA_VOICE_DATA_FILES | Lists data file names. | de-DE_gl0_sg.bin, de-DE_ta.bin, en-GB_kh0_SG.bin, en-GB_ta.bin, en-US_lh0_sg.bin |
| EXTRA_VOICE_DATA_FILES_INFO | A list of voices, presumably correlated with the data files. | deu-DEU, deu-DEU, eng-GBR, eng-GBR, ... |

Figure 16-5 shows the output of a device using the “data status” button in the book’s app. The figure shows that the device fails the “data status” check because it has only four of six languages installed and describes which voices are available and which are missing.