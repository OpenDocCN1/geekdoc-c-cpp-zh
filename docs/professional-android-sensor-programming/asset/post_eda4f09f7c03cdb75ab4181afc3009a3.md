
## LISTING 5-2 (continued)

```java
/**
 * hide the list of sensors and show the sensor display fragment
 * add these changes to the backstack
 */
private void showSensorFragment(Sensor sensor) {
    sensorDisplay.displaySensor(sensor);
    FragmentTransaction ft =
            getActivity().getSupportFragmentManager().beginTransaction();
    ft.hide(this);
    ft.show(sensorDisplay);
    ft.addToBackStack("Showing sensor: " + sensor.getName());
    ft.commit();
}

/**
 * list view adapter to show sensor names and respond to clicks.
 */
private class SensorListAdapter extends ArrayAdapter<Sensor> {
    public SensorListAdapter(Context context, int textViewResourceId,
            List<Sensor> sensors) {
        super(context, textViewResourceId, sensors);
    }

    /**
     * create a text view containing the sensor name
     */
    @Override
    public View getView(final int position, View convertView,
            ViewGroup parent) {
        final Sensor selectedSensor = getItem(position);
        if (convertView == null) {
            convertView =
                    LayoutInflater.from(getContext()).inflate(
                            android.R.layout.simple_list_item_1, null);
        }

        ((TextView) convertView).setText(selectedSensor.getName());

        convertView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (BuildConfig.DEBUG) {
                    Log.d(TAG,
                            "display sensor! " + selectedSensor.getName());
                }
                showSensorFragment(selectedSensor);
            }
        });
        return convertView;
    }
}
```

code snippet SensorSelectFragment.java

## SensorDisplayFragment

SensorDisplayFragment receives the selected sensor, starts listening for data, and displays the data it receives. The onCreateView() method does most of the initialization work, such as getting a reference to the SensorManager. Once onCreateView() is complete, SensorDisplayFragment is ready for SensorSelectorFragment to call displaySensor() with the user’s selected sensor.

To receive sensor data, SensorDisplayFragment registers a SensorEventListener with the SensorManager. Because SensorDisplayFragment implements SensorEventListener, it can register itself to receive sensor events. In order to implement SensorEventListener, SensorDisplayFragment provides concrete implementations for onAccuracyChanged(), and onSensorChanged(). Both methods update the display whenever a sensor reports new data or its accuracy changes.

Because SensorDisplayFragment should receive updates only while it is being displayed, it registers itself with the SensorManager in displaySensor() and unregisters itself when it is not being displayed. SensorDisplayFragment will no longer be displayed when SensorSelectorFragment hides it, or when Android pauses SensorListActivity. Because hiding the fragment does not trigger a call to onPause(), the call to SensorManager.unregisterListener() must occur in both the onPause() (to handle any pauses, such as when the user presses the Home button) and onHiddenChanged() (to handle being hidden). Some apps may need to restart listening for sensors when part of it returns from being hidden or paused. To do so, an app may want to restart the sensing by re-registering the SensorEventListener in the onResume() method and possibly onHiddenChanged().

It is important to remember to unregister sensor listeners whenever they are not in use. Not doing so drains the battery and uses system resources including the garbage collector. Android does not take care of this by itself when another Activity comes to the foreground or when the screen is turned off — it is in the hands of the app developer to control listeners wisely. If Android kills the app, however, it also unregisters listeners.

After registering, SensorManager passes data periodically to the onSensorChanged() method in the form of a SensorEvent. The onSensorChanged() method implementation in SensorDisplayFragment updates the display with the data in SensorEvent. Since the SensorEvent.values array holds different data based on the sensor that produced it, onSensorChanged() must first determine which sensor was the source of this data. Once it determines the source, it shows the sensor data by setting the values and labels of the appropriate TextViews.

Listing 5-3 shows the complete implementation for SensorDisplayFragment.

## LISTING 5-3: Collects and displays data for a particular Sensor.

```java
public class SensorDisplayFragment extends Fragment implements SensorEventListener
{
    private static final String TAG = "SensorDisplayFragment";
    private static final String THETA = "\u03B8";
    private static final String ACCELERATION_UNITS = "m/s²";

    private SensorManager sensorManager;
    private Sensor sensor;
    private TextView name;
    private TextView type;
    private TextView maxRange;
    private TextView minDelay;
    private TextView power;
    private TextView resolution;
    private TextView vendor;
    private TextView maximum;
    private TextView minimum;
    private TextView version;
    private TextView accuracy;
    private TextView timestampLabel;
    private TextView timestamp;
    private TextView timestampUnits;
    private TextView dataLabel;
    private TextView dataUnits;
    private TextView xAxis;
    private TextView xAxisLabel;
    private TextView yAxis;
    private TextView yAxisLabel;
    private TextView zAxis;
    private TextView zAxisLabel;
    private TextView singleValue;
    private TextView cosLabel;
    private TextView cos;

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
        Bundle savedInstanceState)
    {
        View layout = inflater.inflate(R.layout.sensor_view, null);

        sensorManager =
            (SensorManager) getActivity().getSystemService(Context.SENSOR_SERVICE);

        name = (TextView) layout.findViewById(R.id.name);
        type = (TextView) layout.findViewById(R.id.type);
        maxRange = (TextView) layout.findViewById(R.id.maxRange);
        minDelay = (TextView) layout.findViewById(R.id.minDelay);
        power = (TextView) layout.findViewById(R.id.power);
        resolution = (TextView) layout.findViewById(R.id.resolution);
        vendor = (TextView) layout.findViewById(R.id.vendor);
        version = (TextView) layout.findViewById(R.id.version);
        accuracy = (TextView) layout.findViewById(R.id.accuracy);
        timestampLabel = (TextView) layout.findViewById(R.id.timestampLabel);
        timestamp = (TextView) layout.findViewById(R.id.timestamp);
        timestampUnits = (TextView) layout.findViewById(R.id.timestampUnits);
        dataLabel = (TextView) layout.findViewById(R.id.dataLabel);
        dataUnits = (TextView) layout.findViewById(R.id.dataUnits);
        xAxis = (TextView) layout.findViewById(R.id.xAxis);
        xAxisLabel = (TextView) layout.findViewById(R.id.xAxisLabel);
        yAxis = (TextView) layout.findViewById(R.id.yAxis);
        yAxisLabel = (TextView) layout.findViewById(R.id.yAxisLabel);
        zAxis = (TextView) layout.findViewById(R.id.zAxis);
        zAxisLabel = (TextView) layout.findViewById(R.id.zAxisLabel);
        singleValue = (TextView) layout.findViewById(R.id.singleValue);
        cosLabel = (TextView) layout.findViewById(R.id.cosLabel);
        cos = (TextView) layout.findViewById(R.id.cos);

        layout.findViewById(R.id.delayFastest).setOnClickListener(new OnClickListener(){
            @Override
            public void onClick(View v)
            {
                sensorManager.unregisterListener(SensorDisplayFragment.this);
                sensorManager.registerListener(SensorDisplayFragment.this,
                        sensor,
                        SensorManager.SENSOR_DELAY_FASTEST);
            }
        });

        layout.findViewById(R.id.delayGame).setOnClickListener(new OnClickListener(){
            @Override
            public void onClick(View v)
            {
                sensorManager.unregisterListener(SensorDisplayFragment.this);
                sensorManager.registerListener(SensorDisplayFragment.this,
                        sensor,
                        SensorManager.SENSOR_DELAY_GAME);
            }
        });

        layout.findViewById(R.id.delayNormal).setOnClickListener(new OnClickListener(){
            @Override
            public void onClick(View v)
            {
                sensorManager.unregisterListener(SensorDisplayFragment.this);
                sensorManager.registerListener(SensorDisplayFragment.this,
                        sensor,
                        SensorManager.SENSOR_DELAY_NORMAL);
            }
        });
    }
}
```
