```
} catch (FormatException e) {
    Log.e(TAG, "FormatException reading tag");
}
```

However, as with any operation that requires I/O communications, many scenarios can cause the write process to fail, such as:

+   - Attempting to write to a tag that's already read-only.
+   - Attempting to write to a tag that cannot fit the data in your NdefMessage object.
+   - Attempting to write to a tag that does not support NDEF.
+   - I/O errors such as moving the device away from the NFC tag during the write process.

Also, if the tag that you are writing to is not already formatted to accept NDEF data (such as a MIFARE Classic tag), it must be formatted first. Following is the custom writeTag() method used in the demo NFC Inventory app, which you can use for all of your projects, too:

# LISTING 13-3: Write NDEF data to tag method

```
boolean writeTag(NdefMessage message, Tag tag)
{
    int size = message.toByteArray().length;

    try
    {
        Ndef ndef = Ndef.get(tag);
        if (ndef != null)
        {
            ndef.connect();

            if (!ndef.isWritable())
            {
                Toast.makeText(this,
                "Cannot write to this tag. This tag is read-only.",
                Toast.LENGTH_LONG).show();
                return false;
            }
            if (ndef.getMaxSize() < size)
            {
                Toast.makeText(
                this,
                "Cannot write to this tag. Message size (" + size
                + " bytes) exceeds this tag's capacity of "
                + ndef.getMaxSize() + " bytes.",
                Toast.LENGTH_LONG).show();
                return false;
            }
        }

        ndef.writeNdefMessage(message);
        Toast.makeText(this,
```