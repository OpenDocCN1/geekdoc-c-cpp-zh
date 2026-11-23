# LISTING 10-5 (continued)

```
```java
MESSAGE_TEMPERATURE);
    mObj = composeInt(buffer[i + 1], buffer[i + 2]);
    mHandler.sendMessage(m);
    }
    i += 3;
    break;

    default:
    Log.d(TAG, "unknown msg: " + buffer[i]);
    i = len;
    break;
    }
    }
}
```
```

```
```java
private void openAccessory(UsbAccessory accessory)
{
    mFileDescriptor = mUsbManager.openAccessory(accessory);
    if (mFileDescriptor != null)
    {
    mAccessory = accessory;
    FileDescriptor fd = mFileDescriptor.getFileDescriptor();
    mInputStream = new FileInputStream(fd);
    new Thread(null, this, "AOA TempSensor").start();
    Log.d(TAG, "accessory opened");
    showTemp();
    }
    else
    {
    Log.d(TAG, "accessory open fail");
    }
}
```
```

```
```java
private void closeAccessory()
{
    hideTemp();

    try
    {
    if (mFileDescriptor != null)
    {
    mFileDescriptor.close();
    }
    }
    catch (IOException e)
    {
    Log.e(TAG, "Error closing file", e);
    }
    finally
    {
    mFileDescriptor = null;
    }
}
```
```