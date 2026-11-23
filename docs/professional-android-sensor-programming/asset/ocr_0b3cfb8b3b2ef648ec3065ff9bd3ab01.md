```
```java
{
if (temperature != null)
{
// The calibration factors below (4.9, 400, 19.5) come from the
temperature sensor’s datasheet
double voltagemv = temperature * 4.9;
double kVoltageAtZeroCmv = 400;
double kTemperatureCoefficientmvperC = 19.5;
double temperatureC = ((double) voltagemv - kVoltageAtZeroCmv)
/ kTemperatureCoefficientmvperC;
temperatureValue.setText(TEMP_FORMATTER.format(temperatureC));
}
}
```
```

```
```java
private Integer composeInt(byte hi, byte lo)
{
int val = (int) hi & 0xff;
val *= 256;
val += (int) lo & 0xff;
return val;
}
```
```

```
```java
public void run()
{
int ret = 0;
// As explained on http://developer.android.com/guide/topics/usb/accessory.html,
// "The Android accessory protocol supports packet buffers up to 16384 bytes,
// so you can choose to always declare your buffer to be of this size for
// simplicity."
byte[] buffer = new byte[16384];
int i;
while (ret >= 0)
{
try
{
ret = mInputStream.read(buffer);
}
catch (IOException e)
{
break;
}
i = 0;
while (i < ret)
{
int len = ret - i;
switch (buffer[i])
{
case 0x0:
if (len > 3)
{
Message m = Message.obtain(mHandler,
```
```