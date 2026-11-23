```
```xml
xmlns:android="http://schemas.android.com/apk/res/android"
android:orientation="vertical"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
android:padding="10dip"
android:layout_alignParentBottom="true">
<CheckBox
android:id="@+id/checkboxSendLocation"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
android:text="Include Location in Reply"/>
<Button
android:id="@+id/okButton"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
android:text="@string/respondAllClearButtonText"/>
<Button
android:id="@+id/notOkButton"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
android:text="@string/respondMaydayButtonText"/>
<Button
android:id="@+id/autoResponder"
android:layout_width="fill_parent"
android:layout_height="wrap_content"
android:text="Setup Auto Responder"/>
</LinearLayout>
<ListView
android:id="@+id/myListView"
android:layout_width="fill_parent"
android:layout_height="fill_parent"
android:layout_below="@id/labelRequestList"
android:layout_above="@id/buttonLayout"/>
</RelativeLayout>
```
```

4. Update the external strings.xml resource to include the text for each button and default response messages to use when responding, including “I’m safe” or “I’m in danger” messages. You should also define the incoming message text to use when your phone detects requests for status responses.

```
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
<string name="app_name">Emergency Responder</string>
<string name="respondAllClearButtonText">I am Safe and Well</string>
<string name="respondMaydayButtonText">MAYDAY! MAYDAY! MAYDAY!</string>
<string name="respondAllClearText">I am safe and well. Worry not!</string>
<string name="respondMaydayText">Tell my mother I love her.</string>
<string name="querystring">are you ok?</string>
</resources>
```
```