```
String autoRespondPref = getString(R.string.autoRespondPref)
boolean autoRespond = prefs.getBoolean(autoRespondPref, false);
if (autoRespond) {
String responseTextPref =
getString(R.string.responseTextPref);
String includeLocationPref =
getString(R.string.includeLocationPref);
String respondText = prefs.getString(responseTextPref, "");
boolean includeLoc = prefs.getBoolean(includeLocationPref,
false);
respond(_from, respondText, includeLoc);
}
}
```

All code snippets in this example are part of the Chapter 12 Emergency Responder 2 project, available for download at Wrox.com.

You should now have a fully functional interactive and automated emergency responder.

# SUMMARY

The telephony stack is one of the fundamental technologies available on mobile phones. While not all Android devices will necessarily provide telephony APIs, those that do are particularly versatile platforms for person-to-person communication.

Using the telephony APIs you learned how to initiate calls directly and through the dialer. You also discovered how to read and monitor phone, network, data, and SIM states.

Android lets you use SMS to create applications that exchange data between devices and send and receive text messages for your users.

You also learned how to use Intents to allow the SMS applications already available on the phone to send SMS and MMS messages on your behalf.

Chapter 13 explores access to other device communication technologies. You'll investigate network management using Wi-Fi and explore the functionality available through the Bluetooth APIs.