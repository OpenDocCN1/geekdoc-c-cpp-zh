

## 清单 5-2（续）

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

代码片段 SensorSelectFragment.java

## SensorDisplayFragment

SensorDisplayFragment 接收所选传感器，开始监听数据，并显示其接收到的数据。onCreateView() 方法完成大部分初始化工作，例如获取 SensorManager 的引用。onCreateView() 完成后，SensorDisplayFragment 即可准备就绪，供 SensorSelectorFragment 使用用户所选的传感器调用 displaySensor()。

要接收传感器数据，SensorDisplayFragment 向 SensorManager 注册 SensorEventListener。由于 SensorDisplayFragment 实现了 SensorEventListener，它可以自行注册以接收传感器事件。为了实现 SensorEventListener，SensorDisplayFragment 为 onAccuracyChanged() 和 onSensorChanged() 提供了具体实现。每当传感器报告新数据或其精度发生变化时，这两个方法都会更新显示。

由于 SensorDisplayFragment 仅在显示时才应接收更新，因此它会在 displaySensor() 中向 SensorManager 注册自身，并在不再显示时注销自身。当 SensorSelectorFragment 隐藏它，或 Android 暂停 SensorListActivity 时，SensorDisplayFragment 将不再显示。由于隐藏片段不会触发对 onPause() 的调用，因此对 SensorManager.unregisterListener() 的调用必须同时在 onPause()（用于处理任何暂停，例如用户按下主页按钮时）和 onHiddenChanged()（用于处理被隐藏的情况）中进行。某些应用可能需要在部分内容从隐藏或暂停状态返回时重新开始监听传感器。为此，应用可能希望通过在 onResume() 方法中（以及可能在 onHiddenChanged() 中）重新注册 SensorEventListener 来重新启动感应。

重要的是，请记住在传感器监听器不使用时随时注销它们。不这样做会耗尽电池并占用系统资源（包括垃圾回收器）。当另一个 Activity 进入前台或屏幕关闭时，Android 不会自行处理此事——合理控制监听器取决于应用开发者。但是，如果 Android 终止了应用，它也会注销监听器。

注册后，SensorManager 会定期以 SensorEvent 的形式将数据传递给 onSensorChanged() 方法。SensorDisplayFragment 中 onSensorChanged() 方法的实现会使用 SensorEvent 中的数据更新显示。由于 SensorEvent.values 数组包含基于生成该数据的传感器的不同数据，onSensorChanged() 必须首先确定数据的来源传感器。确定来源后，它会通过设置相应 TextView 的值和标签来显示传感器数据。

清单 5-3 展示了 SensorDisplayFragment 的完整实现。

## 清单 5-3：为特定传感器收集并显示数据。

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

