Additionally, the Activity has to manage lifecycle events to handle when the user switches away from the Activity while it is running a SpeechActivator. If this occurs, the Activity needs to stop the SpeechActivator while the user is away and restart it when he or she returns. The SpeechActivatorStartStop class, shown in Listing 19-3, implements the required code.

First, SpeechActivatorStartStop ensures the user cannot accidentally activate speech recognition twice by allowing only one SpeechActivator to run at a time. It also makes sure that it does not execute its complete activated() method multiple times for a single intended activation. SpeechActivatorStartStop accomplishes this by using the isListeningForActivation state variable. The code checks it before starting a SpeechActivator in the startActivator() method and before responding to an activation in the activated() method. SpeechActivatorStartStop needs the check within activated() to make it more robust to errors that could occur due to the asynchronous nature of running the SpeechActivator. The check ensures that if a SpeechActivator happens to call activated() twice before it stops itself, SpeechActivatorStartStop will still respond only once. Also, the check handles the race condition that can occur when the SpeechActivator is in the process of calling activated() while the app has intended to stop it. This could occur, for example, when a user hits the Home button and pressing the Home button makes enough sound to trigger a sound based SpeechActivator. In this example, the SpeechActivator may call activated() while the SpeechActivatorStartStop is in the middle of shutting down.

Second, SpeechActivatorStartStop starts and stops an active SpeechActivator according to the appropriate Activity lifecycle events. It does this by remembering whether or not the SpeechActivator was running when it was paused or destroyed. The onPause() method stores this state within the wasListeningForActivation variable. onResume() restarts the SpeechActivator depending on the value of wasListeningForActivation. If Android destroys SpeechActivatorStartStop, the onSaveInstanceState() and onRestoreInstanceState() methods work to save and restore the wasListeningForActivation value so that onResume() can sufficiently restart the SpeechActivator if necessary.

# LISTING 19-3: Activity to execute a SpeechActivator

```
public class SpeechActivatorStartStop extends Activity implements
SpeechActivationListener
{
    private static final String TAG = "SpeechActivatorStartStop";

    /**
     * store if currently listening
     */
    private boolean isListeningForActivation;

    /**
     * if paused, store what was happening so that onResume can restart it
     */
    private boolean wasListeningForActivation;

    private SpeechActivator speechActivator;
```