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