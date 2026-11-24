
Why is this? It takes power to measure power, and the last thing you want is to drain the battery just from checking the battery state. So, if all you need are snapshots of power usage, the software-only approach may work fine for you. Otherwise, you’ll want to consider the hardware approach. Before examining that approach in detail, the details of our PowerMeter program are worth some commentary.

The .NET Compact Framework does not provide any functions for querying the system battery power state. The PowerMeter program calls the underlying Win32 function through the Platform Invoke (P/Invoke) feature. (We discuss P/Invoke in more detail in Chapter 3, Platform Invoke.) The first thing to remember for all P/Invoke support is the need to add the following line to enable access to the required namespace:

```
using System.Runtime.InteropServices;
```

Listings 2.1 and 2.2 summarize the key parts of the PowerMeter sample. Listing 2.1 shows the P/Invoke declarations for one Win32 function and one Win32 data structure. These definitions come from the file winbase.h. We made some minor changes to the data structure. The changes involve making some of the integers signed, to reflect the fact that the reported values can be either positive or negative. We change the type of the following fields from uint to int: BatteryCurrent, BatteryAverageCurrent, BatterymAHourConsumed, and BatteryTemperature.

### LISTING 2.1: P/Invoke Declarations Needed to Call GetSystemPowerStatusEx2

```
[DllImport("coredll.dll")]
public static extern int
GetSystemPowerStatusEx2(
    ref SYSTEM_POWER_STATUS_EX2 pSystemPowerStatusEx2,
    int dwLen, int fUpdate);
public struct SYSTEM_POWER_STATUS_EX2
{
    public byte ACLineStatus;
    public byte BatteryFlag;
    public byte BatteryLifePercent;
    public byte Reserved1;
    public uint BatteryLifeTime;
    public uint BatteryFullLifeTime;
    public byte Reserved2;
    public byte BackupBatteryFlag;
    public byte BackupBatteryLifePercent;
    public byte Reserved3;
    public uint BackupBatteryLifeTime;
    public uint BackupBatteryFullLifeTime;
    public int BatteryVoltage;
    public int BatteryCurrent;
    public int BatteryAverageCurrent;
    public int BatteryAverageInterval;
    public int BatterymAHourConsumed;
    public int BatteryTemperature;
    public uint BackupBatteryVoltage;
    public byte BatteryChemistry;
};
```

### LISTING 2.2: Timer Function for Querying and Displaying Battery Status

```
private void timerQueryPower_Tick(object sender, EventArgs e)
{
    var spe = new SYSTEM_POWER_STATUS_EX2();
    int size = Marshal.SizeOf(spe);
    int ret = GetSystemPowerStatusEx2(ref spe, size, 1);

    int mWatts = (int)(spe.BatteryCurrent *
    spe.BatteryVoltage)/1000;

    nTime += 5;

    labelBattery.Text = mWatts.ToString("d5") + " mW";
    labelTime.Text = nTime.ToString() + " secs";
}
```

### 2.2.3 Power Measurement Method 2: Dedicated Hardware

The second method for measuring battery usage is a hardware-based approach. It is more precise than the first method because it involves tools that are outside the target hardware. The advantage of this method is much greater accuracy. The software-based approach requires the device itself to do some work, which adds some uncertainty to the numbers that it reports. By contrast, the hardware-based approach does not put any strain on the device itself. Instead, an outside agent provides both power and highly accurate measurements.

A second benefit of the hardware-based approach is greater granularity. As discussed earlier in this chapter, the granularity of the software-based approach is about thirty seconds. In other words, you get about two measurements per minute. The hardware-based approach, on the other hand, provides many measurements per second.

The hardware-based approach also allows power measurements during the entire device life cycle: from boot-up power through when the system enters idle-time operation on through to shutdown. This is probably not terribly important for most application programmers. For anyone building the hardware or doing the low-level device drivers, on the other hand, this can be very useful information.

A disadvantage to the hardware-based approach to power measurement is cost. Power usage hardware is expensive. It is a highly specialized type of hardware, and does not lend itself to being used on desktop or server systems, nor can you take this hardware and use it to measure the power usage of your home refrigerator.

We use the Power Monitor which was purchased from Monsoon Solutions, Inc. (www.msoon.com), of Bellevue, Washington (see Figure 2.2). (Neither author has any affiliation with this company.) As of this writing, the cost of this device is $741 plus shipping, tax, and export charges. We have heard rumors about there being other devices, but have yet to substantiate those rumors or experiment with using other devices.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_88_0.png)

FIGURE 2.2: Power Monitor from Monsoon Solutions, Inc. (Photo by Paul Yao)

Figure 2.2 shows a photograph of the Power Monitor. The two posts in the front are the battery connection terminals. When taking measurements, the Power Monitor provides power to your mobile device in place of the device battery. By serving as the power supply, the Power Monitor is able to precisely report on the amount of power that the mobile device is using.

The first time we connected our Windows Mobile device to the Power Monitor, it took a little longer than we expected. We were proceeding with caution because we wanted to avoid making a wrong connection and burning out the battery (or, worse, our Windows Mobile device). As mentioned, the Power Monitor has two battery connections; but when you look at a typical mobile device battery, you notice that there are four (or more!) connectors. Figuring out the correct connectors to use required a bit of care, but it gets much easier when you realize that on many batteries there are clear markings for the positive (hot) terminal and the negative (ground) terminal. The other connectors are for things such as power usage and temperature monitoring.

Monsoon Solutions provides a multipage document to help explain how to prepare a device battery for a connection to its Power Monitor. Our summary of these preparation instructions is as follows.

- 1. Cover the “+” (positive/red) battery terminal with an insulator (tape works well) so that the battery is not providing any power to the mobile device. Test by trying to turn on the mobile device once you have covered the positive terminal. You should not be able to turn it on.
- 2. Apply a strip of adhesive copper tape over the insulator tape you applied in step 1 so that the copper tape will connect to the mobile device battery terminal.
- 3. Apply a second strip of adhesive copper tape to the “-” (negative/black) battery terminal.
- 4. Connect the red lead from the Power Monitor to the battery’s “+” terminal.
- 5. Connect the black lead from the Power Monitor to the battery’s “-” terminal.
- 6. Launch the software and collect your readings.

Figure 2.3 shows an HTC Kaiser hooked up and running on the power provided by a Monsoon Power Monitor. The Power Monitor hardware collects the power usage data, but the hardware itself does not have a display screen to show its data. Instead, that data gets sent over a USB cable to a desktop Windows system on which you have installed the Monsoon Power Tool software. The software controls the Power Monitor operation and can also collect and display power data. Figure 2.4 shows a screen shot of the Monsoon software showing a graph of some data, in this case the average power consumption of a Windows Mobile device.

## 2.3 Device Power Study

How much power does it actually take to run a Windows Mobile device? To answer this question, we connected our Power Monitor to an HTC Kaiser, a Windows Mobile 6.1 Professional Edition phone. Manufactured by High Tech Computing (HTC), this phone is available to customers in the United States from AT&T under the product name Tilt. We measured the power usage in response to various user actions.

We referred to this phone earlier in the discussion on talk time and standby time. For your convenience, here is a summary of the phone's pertinent details:

- * 1,350 mAh battery
- * 3.7 volt battery
