
```java
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    getLansingDerbyVixens();
}
```

In the following part you are loading up the activity, and telling it to run your getLansingDerbyVixens function.

```java
public void getLansingDerbyVixens() {
    String requestURL = "http://derbynames.gravityworksd.com/DerbyNamesService.svc/DerbyNames?filter=League%20eq%20Lansing%20Derby%20Vixens";
    Log.i("DerbyData", "getSurvey-Starting");
    try {
        URL webRequest = new URL(requestURL);
        URLConnection tc = webRequest.openConnection();
        BufferedReader in = new BufferedReader(new InputStreamReader(tc.getInputStream()));
    }
    Log.i("DerbyData", "- before loading JSON");
    StringBuilder surveyJSON = new StringBuilder();
    String currentLine = "";
    while ((currentLine = in.readLine()) != null) {
        surveyJSON.append(currentLine);
    }
}
```

This continuing function makes a webRequest to your service, takes the content of the response, and reads it in as a string. Because your service returns JSON you can deserialize each item in your JSON string to a DerbyName object using your getDerbyDataFromJSON function.

```java
if (surveyJSON != null) {
    Log.i("DerbyData", "getSurvey-Have data");
    ArrayList<DerbyName> derbyNames = getDerbyDataFromJSON(surveyJSON.toString());
}
```

Next you iterate through the returned ArrayList<DerbyName> object and print each item's properties in the log.

```java
for (DerbyName item : derbyNames) {
    Log.i("DerbyData", String.format("Name=%s: Number=%s: League=%s", item.getName(), item.getNumber(), item.getLeague()));
}
catch (Exception e) {
    Log.e("DerbyData", "Error getting data " + e.getMessage());
}
Log.i("DerbyData", "finished");
}
```

This function takes the JSON string and deserializes it into an ArrayList of DerbyName objects. You iterate through the contents of the returned objects and assign them to properties inside an instance of a DerbyName object, then add it to the ArrayList to be returned to your main function.

```java
public static ArrayList<DerbyName> getDerbyDataFromJSON(String surveyDerby) {
    ArrayList<DerbyName> tmpRtn = new ArrayList<DerbyName>();

    Log.i("DerbyData", "getDerbyDataFromJSON-Starting");

    try {
        JSONObject fullJsonObject = new JSONObject(surveyDerby);
        JSONArray jsonNames = fullJsonObject.getJSONArray("d");

        // loop through each json derby name
        for (int i = 0; i < jsonNames.length(); i++) {
            DerbyName derbyName = new DerbyName();

            JSONObject result = jsonNames.getJSONObject(i);

            derbyName.setDerbyNameId(result.getInt("DerbyNameId"));
            derbyName.setName(result.getString("Name"));
            derbyName.setNumber(result.getString("Number"));
            derbyName.setLeague(result.getString("League"));

            tmpRtn.add(derbyName);
        }
    } catch (JSONException e) {
        Log.e("DerbyData", "getDerbyDataFromJSON-Error converting JSON to Derby Name " + e.getMessage());
    }

    Log.i("DerbyData", "getDerbyDataFromJSON-Finished");

    // return
    return tmpRtn;
}
```

The following class is the DerbyName object you have created to hold the data you get from the web service. You have effectively created an entity to equate to a single item from the service.

```java
public class DerbyName {
    private int DerbyNameId;
    private String Name;
    private String Number;
    private String League;

    public int getDerbyNameId() {
        return DerbyNameId;
    }
    public void setDerbyNameId(int derbyNameId) {
        DerbyNameId = derbyNameId;
    }
    public String getName() {
        return Name;
    }
    public void setName(String name) {
        Name = name;
    }
    public String getNumber() {
        return Number;
    }
    public void setNumber(String number) {
        Number = number;
    }
    public String getLeague() {
        return League;
    }
    public void setLeague(String league) {
        League = league;
    }
}
```

## Long-Running Tasks over the Web

Please be aware that if you are going to be downloading a lot of data over any web request, or if you are in a high-latency situation, you might want to look into using the AsyncTask (http://developer.android.com/reference/android/os/AsyncTask.html) for handling long-running tasks on a background thread. If your main thread hangs for roughly five seconds, you can receive a message like the one shown Figure 6-23.

## GPS

The following function connects to your device's GPS (if available) and displays a toast of your latitude and longitude when you go past its set threshold:

```java
public class SensorsGPS extends Activity {
/** Called when the activity is first created. * /
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    /* Use the LocationManager class to obtain GPS locations * /
    LocationManager locManager = (LocationManager) getSystemService(Context.
LOCATION_SERVICE);
    LocationListener locListener = new MyLocationListener();
    locManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 0, 0,
locListener);
}

/* Class My Location Listener */
public class MyLocationListener implements LocationListener
{
    @Override
    public void onLocationChanged(Location loc) {
        loc.getLatitude();
        loc.getLongitude();

        String Text = "My current location is " + "\nLatitude = " + loc.getLatitude()
        + "\nLongitude = " + loc.getLongitude();

        Toast.makeText(getApplicationContext(), Text, Toast.LENGTH_SHORT).show();
    }

    @Override
    public void onProviderDisabled(String provider)
    {
        Toast.makeText(getApplicationContext(), "GPS Disabled", Toast.LENGTH_SHORT).
        show();
    }

    @Override
    public void onProviderEnabled(String provider) {
        Toast.makeText(getApplicationContext(), "GPS Enabled", Toast.LENGTH_SHORT).
        show();
    }

    @Override
    public void onStatusChanged(String provider, int status, Bundle extras) {}
}
```

![](img/a2ee65fa12dec630c30eee1873b57f84_209_0.png)

FIGURE 6-23: Common error when your Service times out

## Accelerometer

In order to track motion and position of the Android device you will leverage the device's built-in accelerometer as it monitors the x, y, and z axes of the device.

Following is a basic Activity that monitors the Accelerometer in your device:

```java
public class SensorsAccel extends Activity {
    /** Called when the activity is first created. */
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        /* do this in onCreate */
        mSensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        mSensorManager.registerListener(mSensorListener, mSensorManager.
        getDefaultSensor(Sensor.TYPE_ACCELEROMETER), SensorManager.SENSOR_DELAY_NORMAL);
        mAccel = 0.00f;
        mAccelCurrent = SensorManager.GRAVITY_EARTH;
        mAccelLast = SensorManager.GRAVITY_EARTH;
    }

    private SensorManager mSensorManager;
    private float mAccel; // acceleration apart from gravity
    private float mAccelCurrent; // current acceleration including gravity
    private float mAccelLast; // last acceleration including gravity

    private final SensorEventListener mSensorListener = new SensorEventListener() {
        public void onAccuracyChanged(Sensor sensor, int accuracy) {}

        @Override
        public void onSensorChanged(SensorEvent se) {
            float x = se.values[0];
            float y = se.values[1];
            float z = se.values[2];

            mAccelLast = mAccelCurrent;
            mAccelCurrent = (float) Math.sqrt((double) (x*x + y*y + z*z));
            float delta = mAccelCurrent - mAccelLast;
            mAccel = mAccel * 0.9f + delta; // perform low-cut filter
        }
    };

    @Override
    protected void onResume() {
        super.onResume();
        mSensorManager.registerListener(mSensorListener, mSensorManager.
        getDefaultSensor(Sensor.TYPE_ACCELEROMETER), SensorManager.SENSOR_DELAY_NORMAL);
    }

    @Override
    protected void onStop() {
        mSensorManager.unregisterListener(mSensorListener);
        super.onStop();
    }
}
```

## SUMMARY

This chapter outlined the best reasons to target Android as your framework. It covered how to get your development environment configured, gave you solid examples of best practices while developing your application and connecting with the Google Play, and finally how to implement the Derby application with all its respective functionality within Android.

Chapter 7 will cover these same topics using the iOS stack, for targeting iPhone, iPod touch, and iPad devices. Please note that development will require a computer running OSX.
