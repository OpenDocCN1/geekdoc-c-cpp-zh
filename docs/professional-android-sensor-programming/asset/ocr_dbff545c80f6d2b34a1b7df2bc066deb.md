# LISTING 10-5 (continued)

```
if (mUsbManager.hasPermission(accessory)) {
    openAccessory(accessory);
}
else {
    synchronized (mUsbReceiver) {
        if (!mPermissionRequestPending) {
            mUsbManager.requestPermission(accessory,
                    mPermissionIntent);
            mPermissionRequestPending = true;
        }
    }
}
else {
    Log.d(TAG, "*Accessory is null*");
}

@Override
public void onPause() {
    super.onPause();
    closeAccessory();
}

@Override
public void onDestroy() {
    unregisterReceiver(mUsbReceiver);
    super.onDestroy();
}

@Override
public Object onRetainNonConfigurationInstance() {
    if (mAccessory != null) {
        return mAccessory;
    } else {
        return super.onRetainNonConfigurationInstance();
    }
}

private void handleTemperatureMessage(Integer temperature)
```