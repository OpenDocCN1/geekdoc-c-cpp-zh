can set it later within the setTextToSpeechSettings() method. It also creates an anonymous OnInitListener class as the OnInitListener to handle the onInit() callback from TextToSpeech.

# LISTING 16-2: Creates a TextToSpeech object with an OnInitListener

```
```java
private void createTextToSpeech(final Locale locale)
{
    tts = new TextToSpeech(context, new OnInitListener()
    {
        @Override
        public void onInit(int status)
        {
            if (status == TextToSpeech.SUCCESS)
            {
                setTextToSpeechSettings(locale);
            }
            else
            {
                Log.e(TAG, "error creating text to speech");
                callback.onFailedToInit();
            }
        }
    });
}
```
```

setTextToSpeechSettings() either succeeds at configuring TextToSpeech and reports success, or makes a callback depending on whether the device can support the desired language.

# Checking for Language Support using a Locale

setTextToSpeechSettings(), shown in Listing 16-3, checks for language availability. It does this by checking the output from TextToSpeech.isLanguageAvailable(). Depending on the result, it makes different callbacks to TextToSpeech.Initializer.

TextToSpeech.isLanguageAvailable() takes a Locale as input and returns five possible values. If your app is not changing the default language, it should pass in Locale.getDefault(). Following is a summary of the five possible return values and what they mean.

+   - TextToSpeech.LANG_AVAILABLE: TTS is ready, and supports the language.
+   - TextToSpeech.LANG_COUNTRY_AVAILABLE: TTS is ready, and supports the language and country.
+   - TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE: TTS is ready, and supports language, country, and variant.
+   - TextToSpeech.LANG_NOT_SUPPORTED: TTS has failed. The app cannot support the language.
+   - TextToSpeech.LANG_MISSING_DATA: TTS is not ready yet. The app needs make the user download the language data first.