
When an application package is installed, the permissions requested in its manifest are analyzed and granted (or denied) by checks with trusted authorities and user feedback.

Unlike many existing mobile platforms, all Android permission checks are done at installation. Once an application is installed, the user will not be prompted to reevaluate those permissions.

## Declaring and Enforcing Permissions

Before you can assign a permission to an application component, you need to define it within your manifest using the `<permission>` tag as shown in the Listing 15-1.

- LISTING 15-1: Declaring a new permission

```xml
<permission
    android:name="com.paad.DETONATE_DEVICE"
    android:protectionLevel="dangerous"
    android:label="Self Destruct"
    android:description="@string/detonate_description"
/>
```

Within the permission tag, you can specify the level of access that the permission will permit (normal, dangerous, signature, signatureOrSystem), a label, and an external resource containing the description that explains the risks of granting this permission.

To include permission requirements for your own application components, use the `permission` attribute in the application manifest. Permission constraints can be enforced throughout your application, most usefully at application interface boundaries, for example:

- Activities Add a permission to limit the ability of other applications to launch an Activity.
- Broadcast Receivers Control which applications can send broadcast Intents to your Receiver.
- Content Providers Limit read access and write operations on Content Providers.
- Services Limit the ability of other applications to start, or bind to, a Service.

In each case, you can add a `permission` attribute to the application component in the manifest, specifying a required permission string to access each component. Listing 15-2 shows a manifest excerpt that requires the permission defined in Listing 15-1 to start an Activity.

- LISTING 15-2: Enforcing a permission requirement for an Activity

```xml
<activity
    android:name=".MyActivity"
    android:label="@string/app_name"
    android:permission="com.paad.DETONATE_DEVICE">
</activity>
```

Content Providers let you set readPermission and writePermission attributes to offer a more granular control over read/write access.

## Enforcing Permissions for Broadcast Intents

As well as requiring permissions for Intents to be received by your Broadcast Receivers, you can also attach a permission requirement to each Intent you broadcast.

When calling sendIntent, you can supply a permission string required by Broadcast Receivers before they can receive the Intent. This process is shown here:

```
sendBroadcast(myIntent, REQUIRED_PERMISSION);
```

## USING WAKE LOCKS

In order to prolong battery life, over time Android devices will first dim, then turn off the screen, before turning off the CPU. WakeLocks are a Power Manager system Service feature, available to your applications to control the power state of the host device.

Wake Locks can be used to keep the CPU running, prevent the screen from dimming, prevent the screen from turning off, and prevent the keyboard backlight from turning off.

![](img/5eb9f29342b60beb1c2227e9ed685767_513_0.png)

Screen Wake Locks are typically used to prevent the screen from dimming during applications that are likely to involve little user interaction while users observe the screen (e.g., playing videos).

CPU Wake Locks are used to prevent the device from going to sleep until an action is performed. This is most commonly the case for Services started within Intent Receivers, which may receive Intents while the device is asleep. It’s worth noting that in this case the system will hold a CPU Wake Lock throughout the onReceive handler of the Broadcast Receiver.

![](img/5eb9f29342b60beb1c2227e9ed685767_513_1.png)

To create a Wake Lock, call newWakeLock on the Power Manager, specifying one of the following Wake Lock types:

- FULL_WAKE_LOCK Keeps the screen at full brightness, the keyboard backlight illuminated, and the CPU running.
- SCREEN_BRIGHT_WAKE_LOCK Keeps the screen at full brightness, and the CPU running.
- SCREEN_DIM_WAKE_LOCK Keeps the screen on (but lets it dim) and the CPU running.
- PARTIAL_WAKE_LOCK Keeps the CPU running.

```
PowerManager pm = (PowerManager)getSystemService(Context.POWER_SERVICE);
WakeLock wakeLock = pm.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK,
"MyWakeLock");
```

Once you have created it, acquire the Wake Lock by calling acquire. You can optionally specify a timeout to ensure the maximum duration the Wake Lock will be held for. When the action for which you’re holding the Wake Lock completes, call release to let the system manage the power state.

Listing 15-3 shows the typical use pattern for creating, acquiring, and releasing a Wake Lock.

![](img/5eb9f29342b60beb1c2227e9ed685767_514_0.png)

## INTRODUCING ANDROID TEXT TO SPEECH

Android 1.6 (SDK API level 4) introduced the text to speech (TTS) engine. You can use this API to produce speech synthesis from within your applications, allowing them to “talk” to your users.

Due to storage space constraints on some Android devices, the language packs are not always preinstalled on each device. Before using the TTS engine, it’s good practice to confirm the language packs are installed.

Start a new Activity for a result using the ACTION_CHECK_TTS_DATA action from the TextToSpeech.Engine class to check for the TTS libraries.

```
Intent intent = new Intent(TextToSpeech.Engine.ACTION_CHECK_TTS_DATA);
startActivityForResult(intent, TTS_DATA_CHECK);
```

The onActivityResult handler will receive CHECK_VOICE_DATA_PASS if the voice data has been installed successfully.

If the voice data is not currently available, start a new Activity using the ACTION_INSTALL_TTS_DATA action from the TTS Engine class to initiate its installation.

Once you’ve confirmed the voice data is available, you need to create and initialize a new TextToSpeech instance. Note that you cannot use the new TextToSpeech object until initialization is complete. Pass an OnInitListener into the constructor (as shown in Listing 15-4) that will be fired when the TTS engine has been initialized.

- LISTING 15-4: Initializing Text to Speech

```
boolean ttsIsInit = false;
TextToSpeech tts = null;

tts = new TextToSpeech(this, new OnInitListener() {
    public void onInit(int status) {
        if (status == TextToSpeech.SUCCESS) {
            ttsIsInit = true;
            // TODO Speak!
        }
    }
});
```

When Text to Speech has been initialized you can use the speak method to synthesize voice using the default device audio output.

```
tts.speak("Hello, Android", TextToSpeech.QUEUE_ADD, null);
```

The speak method lets you specify a parameter to either add the new voice output to the existing queue, or flush the queue and start speaking straight away.

You can affect the way the voice output sounds using the setPitch and setSpeechRate methods. Each accepts a float parameter that modifies the pitch and speed, respectively, of the voice output.

More importantly, you can change the pronunciation of your voice output using the setLanguage method. This method takes a Locale value to specify the country and language of the text being spoken. This will affect the way that text is spoken to ensure the correct language and pronunciation models are used.

When you have finished speaking, use stop to halt voice output and shutdown to free the TTS resources.

Listing 15-5 determines whether the TTS voice library is installed, initializes a new TTS engine, and uses it to speak in UK English.

- LISTING 15-5: Using Text to Speech

```
private static int TTS_DATA_CHECK = 1;

private TextToSpeech tts = null;

private boolean ttsIsInit = false;

private void initTextToSpeech() {
    Intent intent = new Intent(Engine.ACTION_CHECK_TTS_DATA);
    startActivityForResult(intent, TTS_DATA_CHECK);
}

protected void onActivityResult(int requestCode,
                                int resultCode, Intent data) {
    if (requestCode == TTS_DATA_CHECK) {
        if (resultCode == Engine.CHECK_VOICE_DATA_PASS) {
```
