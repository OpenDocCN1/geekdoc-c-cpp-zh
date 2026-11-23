You must include the main launch Activity and any other screen or dialog that can be displayed. Trying to start an Activity that's not defined in the manifest will throw a runtime exception. Each Activity node supports <intent-filter> child tags that specify which Intents launch the Activity.

```
<activity android:name=".MyActivity" android:label="@string/app_name">
<intent-filter>
<action android:name="android.intent.action.MAIN" />
<category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
</activity>
```

+   service As with the activity tag, create a new service tag for each Service class used in your application. (Services are covered in detail in Chapter 9.) Service tags also support <intent-filter> child tags to allow late runtime binding.

```
<service android:enabled="true" android:name=".MyService"/>
```

+   provider Provider tags specify each of your application's Content Providers. Content Providers are used to manage database access and sharing Providers between applications and are examined in Chapter 7.

```
<provider android:permission="com.paad.My_PERMISSION"
android:name=".MyContentProvider"
android:enabled="true"
android:authorities="com.paad.myapp.MyContentProvider" />
```

+   receiver By adding a receiver tag, you can register a Broadcast Receiver without having to launch your application first. As you'll see in Chapter 5, Broadcast Receivers are like global event listeners that, once registered, will execute whenever a matching Intent is broadcast by the system or an application. By registering a Broadcast Receiver in the manifest you can make this process entirely automatic. If a matching Intent is broadcast, your application will be started automatically and the registered Broadcast Receiver will be run.

```
<receiver android:enabled="true"
android:label="My Receiver"
android:name=".MyIntentReceiver"/>
```

+   uses-permission As part of the security model, uses-permission tags declare the permissions you've determined your application needs to operate properly. The permissions you include will be presented to the user before installation commences. Permissions are required for many of the native Android services, particularly those with a cost or security implication (such as dialing, receiving SMS, or using the location-based services).

```
<uses-permission android:name="android.permission.ACCESS_LOCATION" />
```

+   permission Third-party applications can also specify permissions before providing access to shared application components. Before you can restrict access to an application component, you need to define a permission in the manifest. Use the permission tag to create a permission definition.