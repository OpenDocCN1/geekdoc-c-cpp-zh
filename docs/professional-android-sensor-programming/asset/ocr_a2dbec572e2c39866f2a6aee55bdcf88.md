```
{
  // get the values from the form's text fields;
  Editable nameField = mName.getText();
  Editable ramField = mRAM.getText();
  Editable processorField = mProcessor.getText();

  // create a JSON object out of the values:
  JSONObject computerSpecs = new JSONObject();
  try {
    computerSpecs.put("name", nameField);
    computerSpecs.put("ram", ramField);
    computerSpecs.put("processor", processorField);
  } catch (JSONException e) {
    Log.d(TAG, "Could not create JSON");
  }

  // create a new NDEF record and containing NDEF message using the app's
  // custom MIME type:
  String mimeType = "application/rss.gast.playground.nfc";
  Byte[] nameBytes = mimeType.getBytes(Charset.forName("UTF-8"));
  String data = computerSpecs.toString();
  Byte[] dataBytes = data.getBytes(Charset.forName("UTF-8"));
  Byte[] id = new byte[0];
  NdefRecord record = new NdefRecord(NdefRecord.TNF_MIME_MEDIA,
      nameBytes, id, dataBytes);
  NdefMessage m = new NdefMessage(new NdefRecord[] { record });

  // return the NDEF message
  return m;
}
...
```

The preceding example uses a JSON object but you can define the data payload in any manner that is appropriate for your own unique applications. Just remember to keep in mind the storage size of the NFC tag you will be writing to and choose an appropriate payload schema to accommodate the size limitations.

# Parsing and Reading NDEF Tags

When an NFC tag is scanned, the Android operating system automatically parses the tag meta data and payload data on the tag and encapsulates it into an Intent. Use `getParcelableExtra()` on the Intent object with the item keyword name `NfcAdapter.EXTRA_TAG` to read the Tag object.

```
Tag detectedTag = intent
    .getParcelableExtra(NfcAdapter.EXTRA_TAG);

Log.d(TAG, tag.getId()); // log tag identifier if one is available
```

To find out more information on this Tag object, such as its type, size, or read/write ability, you need to get an instance of an ndef object for the given tag. If your tag was using non-NDEF data, you would instead get an instance of another supported tag technology such as IsoDep or NfcV as