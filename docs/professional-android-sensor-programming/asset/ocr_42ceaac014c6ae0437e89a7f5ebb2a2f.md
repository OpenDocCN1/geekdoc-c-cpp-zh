```
String value = values[i];
if (value.startsWith(SLP_STRING.toLowerCase())
|| value.startsWith(SLP_STRING.toUpperCase()))
{
slpString =
value.substring(SLP_STRING.length());
break;
}
}
```

Upon completion of the code, the sea-level portion of the METAR string is located in the `slpString` variable. As can be verified by the sample JSON response in Listing 9-8, the `slpString` should have a value of 218, which is the encoded value of the sea-level pressure.

To decode the sea-level pressure, the code adds a decimal point before the last character and prepends the string with either 10 or 09. The determination of what to prepend the string with is made by determining which value would make the sea-level pressure closer to 1000. The following code snippet decodes the SLP METAR string:

```
// Decode SLP string into numerical representation
StringBuffer sb = new StringBuffer(slpString);

sb.insert(sb.length() - 1, ".");

float vall = Float.parseFloat("10" + sb);
float val2 = Float.parseFloat("09" + sb);

ms1p =
(Math.abs((1000 - vall)) < Math.abs((1000 - val2)))
? vall
: val2;
```

At this point `MetaAsyncTask.doInBackground()` is finished processing the sea-level pressure from the GeoNames web service, and has passed the response. The Android `AsyncTask` handles passing the return value to `MetaAsyncTask.onPostExecute()`, which either stores the mean sea-level pressure as part of the `DetermineAltitudeActivity` member data, or displays a toast to the user if there was an error.

# Launching MetaAsyncTask

Because device location is needed to retrieve MSLP data from the GeoNames web service, a web service request cannot be made until the app has received location data. Recall from previous chapters that some location providers (especially the GPS provider) may take minutes to return a single location fix. It is often not desirable to block a user from performing a task in an app until a location is received. To combat long time to first fix (TTFF) times, `DetermineAltitudeActivity` makes use of all location providers that are currently enabled (shown in Listing 9-4). Assuming that the user has a location provider other than the GPS provider enabled, the app should receive a location from the location service in a relatively small amount of time. Once a location is received in `DetermineAltitudeActivity.onLocationChanged()`, the method makes the determination on whether or not a request needs to be sent to the web service to refresh MSLP. In addition to