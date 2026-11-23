
## Filtering for generic tags

If you were instead looking to create an IntentFilter for generic tags, you could either add a wildcard data type (*/*) as illustrated in the following code, or use null for the intentFiltersArray parameter. The following two examples are almost equivalent except that the latter will default to NfcAdapter.ACTION_TAG_DISCOVERED instead of NfcAdapter.ACTION_NDEF_DISCOVERED and it will catch all tags.

### Using a wildcard:

```
IntentFilter ndefDetected = new IntentFilter(
    NfcAdapter.ACTION_NDEF_DISCOVERED);
ndefDetected.addDataType("*/*"); //catch all MIME types
mNfcAdapter.enableForegroundDispatch(this, mNfcPendingIntent,
    mNdefExchangeFilters, null);
```

### Using null:

```
mNfcAdapter.enableForegroundDispatch(this, mNfcPendingIntent,
    null, null);
```

Using NDEF_DISCOVERED is preferred in your manifest because TAG_DISCOVERED is the lowest-priority IntentFilter and will react to all scanned NFC tags. However, inside your Activity class (meaning that your app is running and has focus), it doesn’t make much difference between the previous two IntentFilter examples because no other Activity can receive the intent when foreground dispatching is enabled.

If you were looking to create an IntentFilter on a URI such as the previously mentioned Foursquare examples, it may look something like this in your app:

```
IntentFilter ndefDetected = new IntentFilter(
    NfcAdapter.ACTION_NDEF_DISCOVERED);
ndefDetected.addDataScheme("http");
ndefDetected.addDataAuthority("m.foursquare.com", null);
ndefDetected.addDataPath("/venue/", 0);
```

## Foreground NDEF Push

The methods enableForegroundNdefPush() and disableForegroundNdefPush() were made available in API level 10 for sharing NDEF data between Android devices. With the new features of Ice Cream Sandwich, these two methods have been deprecated in favor of setNdefPushMessage() or setNdefPushCallbackMessage() for newer devices. Both of these methods are explored later in the “Peer-to-Peer NFC Sharing” section.

## Reacting to an NDEF Tag

As described in the “In Your AndroidManifest.xml File” section, you can create IntentFilters in your manifest for detecting NDEF tags, or you can create them within your application’s main Activity as described in the “Foreground Dispatching” section.

To handle Intents dispatched when your application is not in the foreground, use getIntent().getAction() in your onResume() method to find out if ACTION_NDEF_DISCOVERED caused the app to start up.

To handle foreground Intents, create an `onNewIntent()` method in your `Activity`. The following code shows the logic for handling both NDEF tags using `ACTION_NDEF_DISCOVERED` and non-NDEF tags using the `ACTION_TAG_DISCOVERED` Intent.

```
public class NFCInventoryActivity extends Activity
{
    //...

    /** Called when the activity will start interacting with the user. */
    @Override
    protected void onResume()
    {
        //...

        // tag received when app is not running and not in the foreground:
        if ((getIntent().getAction()).equals(NfcAdapter.ACTION_NDEF_DISCOVERED))
        {
            NdefMessage[] msgs = getNdefMessagesFromIntent(getIntent());
            //do something with the NDEF messages here
        }

        //...
    }

    /**
     * This is called for activities that set launchMode to "singleTop" or
     * "singleTask" in their manifest package, or if a client used the
     * FLAG_ACTIVITY_SINGLE_TOP flag when calling startActivity(Intent).
     *
     * @Override
     protected void onNewIntent(Intent intent)
     {
         //...

         if (intent.getAction().equals(NfcAdapter.ACTION_NDEF_DISCOVERED))
         {
             NdefMessage[] msgs = getNdefMessagesFromIntent(intent);
             // Do something with the NDEF messages here
         } else if (intent.getAction().equals(NfcAdapter.ACTION_TAG_DISCOVERED))
         {
             Toast.makeText(this,
                 "This NFC tag currently has no inventory NDEF data.",
                 Toast.LENGTH_LONG).show();
         }

         //...
     }
    //...
}
```

Note that `getNdefMessagesFromIntent()` is a custom method that is discussed in the next section on reading tags.

## NdefMessage and NdefRecord

The NdefMessage and NdefRecord classes in the android.nfc.tech package of the Android SDK relate very closely to the NFC Forum’s specifications discussed earlier in “The NDEF Data Format” section. As a refresher, an NDEF message is a container that can hold one or more NDEF records. An NDEF record has a payload and additional meta data such as type, length, and optional payload identifier.

Use getParcelableArrayExtra() on the Intent object with the item keyword name NfcAdapter.EXTRA_NDEF_MESSAGES to get the raw data in Parcels. Assuming that the raw data is not null, you can create an NdefMessage object by iterating over the raw Parcelable object. Or, because there is typically only one message when working with NDEF, use the value at the first index, for example, msgs[0].

```
Parcelable[] rawMsgs = intent
    .getParcelableArrayExtra(NfcAdapter.EXTRA_NDEF_MESSAGES);

NdefMessage[] msgs = new NdefMessage[rawMsgs.length];
for (int i = 0; i < rawMsgs.length; i++) {
    msgs[i] = (NdefMessage) rawMsgs[i];
}
```

There are not many methods for NdefMessage but the most important one to know is getRecords(), which simply returns an array of NdefRecords. Again, for NDEF there is typically only one record so create an NdefRecord from the value in the first index unless you know otherwise.

getPayload() will likely be your most used NdefRecord method, but the following are some examples of common getter methods for NdefRecord and its usage:

```
NdefRecord record = msgs[0].getRecords()[0];

//Returns the variable length payload
byte[] payload = record.getPayload();
Log.d(TAG, new String(payload));

// Returns the optional variable length ID
byte[] id = record.getId();
Log.d(TAG, "id: " + new String(id));

// Returns the variable length Type field
byte[] type = record.getType();
Log.d(TAG, "type: " + new String(type));

// Returns the 3-bit TNF. TNF is the top-level type.
short tnf = record.getTnf();
Log.d(TAG, Short.toString(tnf));
```

So that is an example of reading NDEF data, but what about creating your own? In the case of the demo app, it has three editable text fields in which freeform text strings can be inputted. For readability, the demo app creates a JSON object out of the text field inputs before encoding the values into a byte array to become the NDEF record’s payload.

```
```java
JSONObject computerSpecs = new JSONObject();
// use computerSpecs.put("specTypeName", specTypeFieldValue); to populate JSONObject
String data = computerSpecs.toString();
byte[] dataBytes = data.getBytes(Charset.forName("UTF-8"));
```
```

NdefRecord's instantiation parameters are byte arrays, so you must also encode the custom MIME type into a byte array:

```
```java
String mimeType = "application/root.gast.playground.nfc";
byte[] mimeBytes = mimeType.getBytes(Charset.forName("UTF-8"));
```
```

And because you are not going to use the optional NDEF record identifier, set it to be empty bytes:

```
```java
byte[] id = new byte[0];
```
```

From there, it is as easy as instantiating a new NdefRecord and passing in:

- A 3-bit TNF constant, which is a higher-level constant to indicate what type of payload is being encoded. In this case, Ndef.TNF_MIME_MEDIA has a value of 0x00000002 and indicates that it will follow a standards-based MIME type specification. Other options include:
  - TNF_ABSOLUTE_URI (0x00000003)
  - TNF_EMPTY (0x00000000)
  - TNF_EXTERNAL_TYPE (0x00000004)
  - TNF_UNKNOWN (0x00000005)
  - TNF_WELL_KNOWN (0x00000001)

- The MIME type as a byte array

- The ID as a byte array

- The payload data as a byte array

This code creates an NdefMessage by passing in the newly created NdefRecord as a parameter:

```
```java
NdefRecord record = new NdefRecord(NdefRecord.TNF_MIME_MEDIA,
mimeBytes, id, dataBytes);
NdefMessage m = new NdefMessage(new NdefRecord[] { record });
```
```

An example of creating an NdefRecord for a URI would look like the following:

```
```java
byte[] uriBytes = "http://m.foursquare.com/venue/128530"
.getBytes(Charset.forName("US-ASCII"));
byte[] id = new byte[0];
byte[] emptyPayload = new byte[0];
NdefRecord record = new NdefRecord(NdefRecord.TNF_MIME_MEDIA,
uriBytes, id, emptyPayload);
NdefMessage m = new NdefMessage(new NdefRecord[] { record });
```
```

For your reference, Listing 11-2 provides the full createNdefFromJson() custom method.

## LISTING 11-2: NDEF creation method

```
```java
public class NFCInventoryActivity extends Activity {
...
private NdefMessage createNdefFromJson()
```
```
