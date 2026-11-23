# NdefMessage and NdefRecord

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