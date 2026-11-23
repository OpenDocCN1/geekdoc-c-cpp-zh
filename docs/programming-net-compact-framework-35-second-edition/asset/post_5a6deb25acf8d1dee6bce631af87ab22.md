
```csharp
labelUsage.Text = g_CurrentCost.strUsageSummary;
labelRate.Text = g_CurrentCost.strRateSummary;
labelCost.Text = g_CurrentCost.strCostSummary;
}
private void menuProvider_Click(object sender, EventArgs e)
{
    var mi = (MenuItem)sender;
    g_CurrentProvider = mi.Text;
    Recalc();
}
private void menuExit_Click(object sender, EventArgs e)
{
    Close();
}
private void comboDate_SelectedIndexChanged(object sender, EventArgs e)
{
    Recalc();
}
}
```

## LISTING 10.10: Cost Calculations Done by the Cost Class

```csharp
class Cost
{
    public string strCostSummary;
    public string strUsageSummary;
    public string strRateSummary;
    private DailyUsage m_usage;
    private float[] m_HourlyRate;
    private float m_BaseRate;
    private float[] m_HourlyCost;
    public Cost(DateTime dt, string strProv,
        string Customer)
    {
        // Fetch the customer usage information.
        UsageClient usage = new UsageClient();
        m_usage = usage.GetDailyUsage(Customer, dt);
        // Create a provider client instance.
        ProviderClient provider = new ProviderClient();
        Rate r = null;
        // Initialize various arrays.
        m_HourlyRate = new float[24];
        m_HourlyCost = new float[24];

        // Loop through 24 hours, calculating
        // hourly and total cost.
        int year, month, day;
        year = dt.Year;
        month = dt.Month;
        day = dt.Day;
        DateTime dtNow = new DateTime(year, month, day, 0, 0, 0);

        // Fetch base rate
        // Ignoring time-of-day benefits for now
        // Sorry Portland!
        r = provider.GetProviderRate(strProv, dtNow);
        m_BaseRate = r.BaseRate;

        // Set summary values to zero.
        double dTotalCost = 0;
        double dTotalWatts = 0;

        for (int i = 0; i < 24; i++)
        {
            m_HourlyRate[i] = m_BaseRate;
            m_HourlyCost[i] = m_BaseRate * m_usage.Wh[i];

            dTotalCost += (double)m_HourlyCost[i];
            dTotalWatts += (double)m_usage.Wh[i];
            dtNow.AddHours(1);
        }

        strUsageSummary = "Total Watt Hours = " +
            dTotalWatts.ToString("#,0.00");

        strRateSummary = "Electricity Rate = " +
            m_BaseRate.ToString("#0.0000") + " per kWh";

        dTotalCost = dTotalCost / 1000.00;
        strCostSummary = "Total Cost = $" +
            dTotalCost.ToString("#,0.00");

    }
}
```

## 10.4 Conclusion

If you have been a developer for any length of time, you have probably seen a lot of different ways to package and ship code. From static libraries to DLLs to COM libraries, you might wonder whether we need yet another way to package services.

We hope this coverage of WCF programming for Windows Mobile has convinced you that the architecture of WCF is clean and nicely put together. Whether you spend your time on the server side of WCF or on the client side, you can focus your time and energy on adding real value and letting the WCF infrastructure do what needs to be done to connect clients and servers in a transparent manner.

This page intentionally left blank

## 11. Creating Graphical Output

This chapter covers the fundamentals of creating graphical output.

THIS CHAPTER DESCRIBES the process of drawing in a .NET Compact Framework program. We prefer using .NET Compact Framework classes whenever possible, but from time to time we may use P/Invoke to drill down to the underlying Win32 API substrate. This chapter and the one that follows discuss the fundamentals for creating graphical output.

### 11.1 An Introduction to .NET Compact Framework Graphics

In general, programs do not directly touch hardware to draw. Instead, programs use graphical libraries for drawing. Those libraries, in turn, rely on device drivers to touch the underlying hardware. And so, graphical output typically involves these software layers:

- Drawing program
- Graphics function library
- Graphics device driver (display driver or printer driver)

The core graphics library on desktop Windows is the Graphics Device Interface (GDI, gdi32.dll). With .NET, Microsoft added a second library (GDI+, gdiplus.dll) to add new drawing support. While GDI+ was intended to support managed-code drawing, the library is also accessible from native-mode application programmers: The library can be called from unmanaged (native-mode) C++ programs. On the desktop, these two graphics libraries—GDI and GDI+—provide the underpinnings for all of the .NET graphics classes. And so, with .NET Framework programs running on the Windows desktop, the architecture of graphical output involves the following elements:

- Managed-code program
- Shared managed-code library (System.Drawing.dll)
- GDI+ native-code library (gdiplus.dll)
- GDI native-code library (gdi32.dll)
- Graphics device driver (display driver or printer driver)

Windows CE supports a select set of GDI drawing functions. There is no library explicitly named “GDI” in Windows CE. Instead, the graphical output functions reside in the COREDLL.DLL library. These functions are exactly like their desktop counterparts, so even if there is no library named “GDI” in Windows CE, we refer to these functions as “GDI functions.”

Of the desktop’s 400 or so GDI functions, only 85 exist in Windows CE. Windows CE has no GDI+ drawing functions. This limits the extent to which Windows CE can support .NET drawing functions.

With these limits, you might wonder whether Windows CE can create interesting graphical output. The answer is a resounding “yes!” The functions that are present were hand-picked as the ones that programs tend to use most. It represents a good set of text, raster, and vector functions so that programs can draw rich text output, display bitmaps in a wide range of formats, and draw complex vector objects.

On both desktop and compact versions, the main .NET graphical library is System.Drawing.dll. At 59KB, the .NET Compact Framework library is significantly smaller than its 616KB desktop counterpart. While the desktop library supports five namespaces, the .NET Compact Framework version supports one: System.Drawing (plus tiny fragments of two other namespaces). The architecture for drawing from a .NET Compact Framework program is as follows:

- Managed-code program
- Managed-code library (System.Drawing.dll)
- GDI functions in the native-code library (COREDLL.DLL)
- Graphics device driver (display or printer)

From the arrangement of these software layers, a savvy .NET Compact Framework programmer can divine two interesting points: (1) The managed-code library depends on the built-in GDI drawing functions, and managed-code programs can do the same; and (2) as on the desktop, display screens and printers require a dedicated graphics driver to operate.

#### 11.1.1 Drawing Surfaces

On the Windows desktop, there are four types of drawing surfaces:

- 1. Display screens
- 2. Printers
- 3. Bitmaps
- 4. Metafiles

When we use the term drawing surface, we mean either a physical drawing surface or a logical drawing surface. Two of the four drawing surfaces in the list are physical drawing surfaces, which require dedicated device drivers: display screens and printers. The other two drawing surfaces are logical drawing surfaces: bitmaps and metafiles. These latter two store pictures for eventual output to a device.

Bitmaps and metafiles are similar enough that they share a common base class in the desktop .NET Framework: the Image class. Metafiles are not officially supported in Windows CE, however, and so their wrapper, the Metafile class, does not exist in the current version of the .NET Compact Framework. Because metafiles might someday be supported in a future version of the .NET Compact Framework, they are worth a brief mention here.

##### 11.1.1.1 Display Screens

The display screen plays a central role in all GUI environments because it is on the display screen that a user interacts with the various GUI applications. The real stars of the display screen are the windows after which the operating system gets its name. A window acts as a virtual console for interacting with a user. The physical console for a desktop PC consists of a display screen, a mouse, and a keyboard. On a PocketPC, the physical console is made up of a display screen, a stylus and a touch-sensitive screen for pointing, and hardware buttons for input (supported, of course, by the on-screen keyboard).

All graphical output on the display screen is directed to one window or another. Enforcement of window boundaries relies on clipping. Clipping is the establishment and enforcement of drawing boundaries; a program can draw inside clipping boundaries but not outside them. The simplest clipping boundaries are a rectangle. The area inside a window where a program may draw is referred to as the window's client area.

##### 11.1.1.2 Printers

Printers are the best-established and most-connected peripherals in the world of computers. While some industry pundits still rant about the soon-to-arrive paperless office, just the opposite has occurred. Demand for printed output has continued to go up, not down. Perhaps the world of computers—with its flashing LCD displays, volatile RAM, and ever-shrinking silicon—makes a person want something that is more real.

Printing from Windows CE-powered devices is still in its infancy, which is a nice way to say that it is not well supported. The official story is that users have not asked for it—in other words, there is not a good enough business case for adding better printing support. Sometime that may change, but until then you are on your own when it comes to creating hard-copy output from a Windows Mobile device.

##### 11.1.1.3 Bitmaps

Bitmaps provide a way to store a picture. Like its desktop counterparts, Windows CE supports device-independent bitmaps (DIBs) as first-class citizens. In-memory bitmaps can be created of any size and treated like any other drawing surface. After a program has drawn to a bitmap, that image can be put on the display screen.

If you look closely, you can see that Windows CE and the .NET Compact Framework support other raster formats. Supported formats include GIF, PNG, and JPEG. When Visual Studio .NET reads files with these formats (which it uses for inclusion in image lists, for example), it converts the raster data to a bitmap. The same occurs when a PNG or JPEG file is read
