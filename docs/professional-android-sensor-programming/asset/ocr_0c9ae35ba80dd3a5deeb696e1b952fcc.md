As more devices become NFC enabled, we can move from simply thinking of NFC as being a passive, one-sided conversation into one that is peer-to-peer. Android Beam, released with the latest Android 4.0 release, should open up new possibilities for interactions on the go.

With the newest Android APIs, if a specified `activity` is in the foreground and it is touched to another NFC-enabled device with its screen unlocked, a prompt on the device running the activity will appear requesting to "beam" to the other device. The receiver can then accept or deny the beam request.

Depending on the data format, the receiving phone does not even need to be running Ice Cream Sandwich. It could be a Nexus S running Gingerbread!

# # Peer-to-Peer Android APIs

Iterating upon the inventory tracking example, imagine that you are in the middle of updating a computer, but you are interrupted by an emergency. You must leave immediately but don't want to lose your edits to the text fields you've already made. You have your coworker come over and beam him or her your current text field values.

You need to be aware of only a few new APIs to get your app enabled to send peer-to-peer NFC data, so if you already have an app NFC-ready, it should only be a few lines of code to get your NFC data sharing working.

In API level 10, a pair of methods were introduced in the `NfcAdapter`: class for peer-to-peer shar‐ ing: `enableForegroundNdefPush()` and `disableForegroundNdefPush()`. These two methods have since been deprecated in API level 14 to make way for `setNdefPushMessage()` to automati‐ cally beam a predefined NDEF message and `setNdefPushMessageCallback()` to construct the `NdefMessage` object on demand before beaming.

To take advantage of Android Beam, your activity must implement the `android.nfc.NfcAdapter.CreateNdefMessageCallback` interface, which means you must implement a create‐ `NdefMessage()` method in your `Activity`.

The following shows how little code you need to add to get the inventory demo working peer-to-peer by leveraging the already existing `createNdefMessage()` method. The receiving phone will read the beaming phone exactly like a regular NFC sticker.

```
import android.nfc.NfcAdapter.CreateNdefMessageCallback;

public class NFCInventoryActivity extends implements
CreateNdefMessageCallback
{
    //...

    NfcAdapter mNfcAdapter;

    //...

    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        //...
```