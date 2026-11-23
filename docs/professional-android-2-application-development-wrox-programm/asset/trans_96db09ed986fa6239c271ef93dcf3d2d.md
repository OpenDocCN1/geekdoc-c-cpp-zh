

<receiver android:name=".EarthquakeAlarmReceiver">
<intent-filter>
<action
android:name="com.paad.earthquake.ACTION_REFRESH_EARTHQUAKE_ALARM"
/>
</intent-filter>
</receiver>

- 5. 在 EarthquakeService 中，更新 onCreate 方法以获取 AlarmManager 的引用，并创建一个新的 PendingIntent，当闹钟触发时将被触发。你也可以移除 timerTask 的初始化。

    AlarmManager alarms;
    PendingIntent alarmIntent;

    @Override
    public void onCreate() {
    int icon = R.drawable.icon;
    String tickerText = "New Earthquake Detected";
    long when = System.currentTimeMillis();
    newEarthquakeNotification =
    new Notification(icon, tickerText, when);
    alarms = (AlarmManager)getSystemService(Context.ALARM_SERVICE);
    String ALARM_ACTION =
    EarthquakeAlarmReceiver.ACTION_REFRESH_EARTHQUAKE_ALARM;
    Intent intentToFire = new Intent(ALARM_ACTION);
    alarmIntent =
    PendingIntent.getBroadcast(this, 0, intentToFire, 0);
    }

- 6. 修改 onStartCommand 方法，设置重复闹钟而不是使用 Timer 来安排刷新（如果启用了自动更新）。设置具有相同操作的新 Intent 将自动取消任何先前的闹钟。抓住这个机会修改返回结果。不要将 Service 设置为粘性，而是返回 Service.START_NOT_STICKY。在第 7 步中，当后台刷新完成时你将停止 Service，使用闹钟保证将在指定的更新频率发生另一次刷新，因此如果 Service 在刷新过程中被杀死，系统无需重新启动它。

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
    SharedPreferences prefs =
    getSharedPreferences(Preferences.USER_PREFERENCE,
    Activity.MODE_PRIVATE);
    int minMagIndex = prefs.getInt(Preferences.PREF_MIN_MAG, 0);
    if (minMagIndex < 0)
    minMagIndex = 0;
    int freqIndex = prefs.getInt(Preferences.PREF_UPDATE_FREQ, 0);
    if (freqIndex < 0)
        freqIndex = 0;

    boolean autoUpdate =
        prefs.getBoolean(Preferences.PREF_AUTO_UPDATE, false);

    Resources r = getResources();
    int[] minMagValues = r.getIntArray(R.array.magnitude);
    int[] filterValues = r.getIntArray(R.array.update_freq_values);

    minimumMagnitude = minMagValues[minMagIndex];
    int updateFreq = filterValues[freqIndex];

    if (autoUpdate) {
        int alarmType = AlarmManager.ELAPSED_REALTIME_WAKEUP;
        long timeToRefresh = SystemClock.elapsedRealtime() +
            updateFreq*60*1000;
        alarms.setRepeating(alarmType, timeToRefresh,
            updateFreq*60*1000, alarmIntent);
    }
    else
        alarms.cancel(alarmIntent);

    refreshEarthquakes();

    return Service.START_NOT_STICKY;
    }

- 7. 在 EarthquakeLookupTask 中，填充 onPostExecute 存根以在后台刷新完成时调用 stopSelf。因为异步查找任务仅从 onStartCommand 内部调用，并且仅在未运行时调用，这确保 Service 永远不会被过早终止。

    @Override
    protected void onPostExecute(Void result) {
        stopSelf();
    }

- 8. 移除 updateTimer 实例变量和 TimerTask 实例 doRefresh。

本示例中的所有代码片段均属于第 9 章 Earthquake 4 项目，可在 Wrox.com 下载。

## 摘要

后台服务是在 Android 平台上开发应用程序的最具说服力的理由之一，但使用它们会给你的应用程序带来几种复杂性。在本章中，你学习了如何使用这些后台应用程序组件，在应用程序在后台运行时执行处理。

你了解了 Toasts，即短暂的消息框，可让你在不抢占焦点或中断用户工作流的情况下向用户显示信息。

你使用了通知管理器，从服务和活动中向用户发送警报，使用自定义 LED、振动模式和音频文件来传达详细的事件信息。你学习了如何（以及何时）创建正在进行的通知，以及如何自定义其扩展状态窗口布局。

使用闹钟，你可以安排一次性和重复的事件，这些事件会广播 Intent 或启动服务。

本章还演示了如何：

- 将服务绑定到活动，以使用比简单 Intent 额外数据更详细、更结构化的接口。
- 通过将耗时的处理（如网络查找）移动到使用 AsyncTask 的工作线程，确保你的应用程序保持响应。
- 在使用可视控件和 Toasts 执行操作时，使用处理程序将子线程与主应用程序 GUI 同步。

在第 10 章中，你将学习如何将应用程序集成到主屏幕。从创建动态、交互式的主屏幕小部件开始，你将继续创建实时文件夹和实时壁纸。最后，你将了解快速搜索框，并学习如何将应用程序的搜索结果呈现到主屏幕搜索小部件。

## 侵入手机顶部

## 本章内容

- 创建主屏幕小部件
- 实现实时文件夹
- 向应用程序添加搜索
- 将搜索结果呈现到快速搜索框
- 创建实时壁纸

小部件、实时文件夹、实时壁纸和快速搜索框让你在用户的主屏幕上占据一席之地，提供通往你应用程序的窗口，或直接在主屏幕上提供独立的信息来源。它们对用户和开发人员来说是一项令人兴奋的创新，提供了以下优势：

- 用户无需打开应用程序即可即时访问有趣的信息。
- 开发人员可以直接从主屏幕获得进入其应用程序的入口。

一个有用的小部件、实时文件夹或动态壁纸会降低应用程序被卸载的可能性，并增加其被使用的可能性。

权力越大，责任越大。小部件作为主屏幕进程的子进程不断运行。创建小部件时，你需要特别小心，以确保它们保持响应且不会耗尽系统资源。

本章演示了如何创建和使用 App Widgets、实时文件夹和实时壁纸，详细说明它们是什么、如何使用它们，以及将交互性融入这些应用程序组件的一些技术。

它还描述了如何将 Android 搜索框架集成到你的应用程序中，并将搜索结果呈现到快速搜索框。

## 介绍主屏幕小部件

小部件，更准确地说是 `AppWidget`s，是可以添加到其他应用程序中的可视应用程序组件。最著名的示例是默认的 Android 主屏幕，用户可以在其中添加小部件到他们的手机——尽管如果你愿意，你创建的任何应用程序都可以成为 `AppHost` 并支持第三方小部件。

小部件使你的应用程序能够直接在用户的主屏幕上拥有一块交互式屏幕空间和一个入口。一个好的 App Widget 提供有用、简洁且及时的信息，且资源成本最小。

小部件可以是独立的应用程序（例如原生时钟），也可以是较大应用程序的紧凑但高度可见的组件——例如日历和媒体播放器小部件。

图 10-1 显示了 Android 设备上可用的四个标准主屏幕小部件：搜索框、电源控制、新闻和天气、以及媒体播放器。

![](img/5eb9f29342b60beb1c2227e9ed685767_361_0.png)

图 10-1

> 要将小部件添加到主屏幕，长按一块空白空间并选择小部件。你将看到可用小部件列表。添加一个后，你可以通过长按它并将其拖到屏幕周围来移动它。通过将小部件拖到屏幕底部的垃圾桶图标来删除小部件。

嵌入到主屏幕中的小部件在主屏幕的进程中托管。它们将根据其更新频率唤醒设备，以确保每个小部件在可见时都是最新的。作为开发人员，创建小部件时需要格外小心，以确保更新频率尽可能低，并且在更新方法中执行的代码是轻量级的。

以下各节展示了如何创建小部件，并描述了执行更新和添加交互的一些最佳实践。

## 创建 App Widgets

App Widgets 实现为 `IntentReceiver`s。它们使用 `RemoteView`s 来更新托管在另一个应用程序进程中的视图层次结构；在大多数情况下，该主机进程是主屏幕。

