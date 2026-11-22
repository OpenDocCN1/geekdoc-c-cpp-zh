
```c
c--;
if(c < min || c == 255)c = max;    // Decrement value
// If less than min, rollover to max
}
ByteToStr(c, Txt);                 // Convert selected value to string
Lcd_Out(2,1,Txt);                  // Display selected value on LCD
Delay_Ms(10);
while(MODE == 0);                  // Wait until MODE button is released
return c;                          // Return selected number to calling program
}
```

```c
//
// This function sets the RTC with the new Date and Time values. The number to be sent to
// the RTC chip is divided by 10, shifted left 4 digits, and the remainder is added to it. Thus
// for example if the number is decimal 25, it is converted into bit pattern '0010 0101' and
// stored at the appropriate RTC memory location
//
void set_RTC()
{

// Convert Date and Time into a format compatible with the RTC chip
//
seconds = ((newseconds / 10) << 4) + (newseconds % 10);
minutes = ((newminutes / 10) << 4) + (newminutes % 10);
hours   = ((newhour   / 10) << 4) + (newhour   % 10);
month   = ((newmonth  / 10) << 4) + (newmonth  % 10);
day     = ((newday / 10) << 4) + (newday % 10);

I2C1_Start();                    // Send START bit to RTC chip
I2C1_Wr(0xA0);                   // Address the RTC chip
I2C1_Wr(0x00);                   // Start from address 0
I2C1_Wr(0x80);                   // Pause RTC counter
I2C1_Wr(0x00);                   // Write to hundredths memory location
I2C1_Wr(hundredths);             // Write to hundredths memory location
I2C1_Wr(seconds);                // Write to seconds memory location
I2C1_Wr(minutes);                // Write to hours memory location
I2C1_Wr(hours);                  // Write to year memory location
I2C1_Wr(day);                    // Write to day/day memory location
I2C1_Wr(month);                  // Write to month memory location
I2C1_Stop();                     // Send STOP bit

I2C1_Start();                    // Send START bit to RTC chip
I2C1_Wr(0xA0);                   // Address the RTC chip
I2C1_Wr(0);                      // Start from address 0 (Configuration reg.)
I2C1_Wr(0);                      // Write 0 to Configuration reg to start counter
I2C1_Stop();                     // Send STOP bit
}
```

```c
//
// This function sets the RTC alarm. The alarm is configured to occur every day
// at the set time. The BUZZER sounds when the alarm occurs
//
// void Set_RTC_Alarm()
// {
// // Convert Alarm Time into a format compatible with the RTC chip. For daily Alarm
// // setup the Date fields (day, month, year) are ignored
//
seconds = ((newseconds / 10) << 4) + (newseconds % 10);
minutes = ((newminutes / 10) << 4) + (newminutes % 10);
hours = ((newhour / 10) << 4) + (newhour % 10);
```

```c
I2C1_Start(); // Send START bit to RTC chip
I2C1_Wr(0xD0); // Address the RTC chip
I2C1_Wr(0x00); // Start from address 0
I2C1_Wr(0x00); // Enable Alarm Control register
I2C1_Stop();
```

```c
I2C1_Start(); // Address the RTC chip
I2C1_Wr(0xD0); // Start from address 8
I2C1_Wr(0x08); // Enable Daily alarms, enable INT output
I2C1_Wr(0x00); // Write to hundredths memory location
I2C1_Wr(0x00); // Write to seconds memory location
I2C1_Wr(minutes); // Write to minutes memory location
I2C1_Wr(hours); // Write to hours memory location;
I2C1_Stop(); // Send STOP bit
```

```c
// This function stops the alarm by clearing the timer register of the
// control and status register
//
// void Reset_Alarm_Flag()
// {
I2C1_Start(); // Send START bit to RTC chip
I2C1_Wr(0xD0); // Address the RTC chip
I2C1_Wr(0x00); // Start from address 0
I2C1_Wr(0x00); // Reset Alarm flag
I2C1_Stop(); // Send STOP bit
}
```

```c
void main()
{
ANSELB = 0; // Configure PORTB as digital
ANSELD = 0; // Configure PORTD as digital
TRISC.RC2 = 1; // Alarm INT input
TRISD.RD0 = 1; // Configure RD0 (MODE) as input
TRISD.RD1 = 1; // Configure RD1 (UP) as input
TRISD.RD2 = 1; // Configure RD2 [DOWN] as input
TRISD.RD3 = 1; // Configure RD3 [ALARM setup]
TRISD.RD4 = 1; // Configure RD4 as input [Alarm STOP]
TRISD.RD7 = 0; // Alarm LED is output
ALARM_LED = 0; // Alarm LED off to start with
Lcd_Init(); // Initialize LCD
Lcd_Cmd(_LCD_CURSOR_OFF); // Disable cursor
Lcd_Cmd(_LCD_CLEAR); // Clear LCD

I2C1_Init(100000); // Initialize I2C module
//
// If the MODE button is pressed on startup we must get into SETUP phase
//
if(MODE == SETUP) // If CLOCK SETUP mode
{
    while(MODE == SETUP); // Wait until MODE button is released
    // Get current day
    newday = Set_Date_Time("DAY*", 1, 31);
    // Get current month
    newmonth = Set_Date_Time("MONTH*", 1, 12);
    // Get current year (2013's): 3, 126;
    newyear = Set_Date_Time("YEAR (2013's):", 3, 126);
    // Get current year (201x)
    newyear = Set_Date_Time("YEAR", 0, 23);
    // Get current minutes
    newminutes = Set_Date_Time("MINUTES", 0, 59);
    // Get current seconds
    newseconds = Set_Date_Time("SECONDS", 0, 59);
    //
    // We have got all the new Date and Time values. Now set the RTC with these values
    //
    Set_RTC();
}
if(ALARM_SETUP == 0) // If ALARM SETUP mode
{
    while(ALARM_SETUP == 0); // Wait until ALARM button is released
    // Get current ALARM HOUR's: 0, 23;
    newhour = Set_Date_Time("ALARM HOUR's:", 0, 23);
    // Get current ALARM MIN's: 0, 59;
    newminutes = Set_Date_Time("ALARM MIN's:", 0, 59);
    // Get current ALARM SECS: 0, 59;
    newseconds = Set_Date_Time("ALARM SECS:", 0, 59);
    //
    // We have got the Day Time alarm. Now set the RTC clock to generate alarm
    // at this time every day. Sound the BUZZER when alarm is generated.
    //
    Set_RTC_Alarm();
}

//
// Read the Date and Time from the RTC chip and display on the LCD in the following format:
// Row 1: dd-mm-yyyy
// Row 2: hh:mm:ss
//
Lcd_Out(1, 1, "dd-mm-2013");
Lcd_Out(2, 1, "hh:mm:ss");
while(1)
{
  Read_Date_Time();            // Read Date and Time from RTC chip
  Convert_Date_Time();         // Convert into a form to display
  Display_Date_Time();         // Display Date and Time on the LCD

  if(ALARM_INT == 0)           // If alarm occurred (active LOW)
  {
    ALARM_LED = 1;             // Turn ON ALARM LED
    if(STOP_ALARM == 0)        // If STOP ALARM button pressed
    {
      ALARM_LED = 0;           // Turn OFF ALARM LED
      Reset_Alarm_Flag();      // Reset alarm flag back to 1
    }
  }
}
```

- Electronic games,
- Personal digital assistants (PDAs),
- Mobile phones,
- Embedded electronic systems.

Figure 7.70 shows the picture of a typical SD card.

![](img/1211a917271e756b4192a7e17be95088_446_0.png)

## Figure 7.70: A Typical SD Card.

## Table 7.5: Different Size SD Card Specifications.

| | Standard SD | miniSD | microSD |
|---|---|---|---|
| Dimensions | 32 × 24 × 2.1 mm | 21.5 × 20 × 1.4 mm | 15 × 11 × 1 mm |
| Card weight | 2.0 g | 0.8 g | 0.25 g |
| Operating voltage | 2.7–3.6 V | 2.7–3.6 V | 2.7–3.6 V |
| Write protect | Yes | No | No |
| Pins | 9 | 11 | 8 |
| Interface | SD or SPI | SD or SPI | SD or SPI |
| Current consumption | 100 mA (Write) | 100 mA (Write) | 100 mA (Write) |

The SD card is a flash memory storage device designed to provide a high capacity, nonvolatile, and rewritable storage in small size. The memory capacity of the SD cards is increasing all the time. Currently, they are available in capacities from several gigabytes to >128 GB. SD cards are available in three sizes: standard SD card, miniSD card, and the microSD card. Table 7.5 lists the main specifications of different size cards.

SD card specifications are maintained by the SD Card Association, which has >600 members. MiniSD and microSD cards are electrically compatible with the standard SD cards, and they can be inserted in special adapters and used as standard SD cards in standard card slots.

SD card speeds are measured in three different ways: in kilobytes per second (kB/s), in megabytes per second (MB/s), or in an “x” rating similar to that of CD-ROMs where “x” is the speed corresponding to 150 kB/s. Thus, the various “x” based speeds are as follows:

- 4x: 600 kB/s,
- 16x: 2.4 MB/s,
- 40x: 6.0 MB/s,
- 66x: 10 MB/s.

As far as the memory capacity is concerned, we can divide SD cards into three families: Standard-Capacity (SDSC), High-Capacity (SDHC), and eXtended-Capacity (SDXC). SDSC are the older cards with capacities 1–2 GB. SDHC have capacities 4–32 GB, and SDXC cards have capacities >32–128 GB. The SD and SDHC families are available in all three sizes, but the SDXC family is not available in the mini size.

In the projects in this book, we shall be using the standard SD cards only. The use of the smaller size SD cards is virtually the same and is not described here any further.

SD cards can be interfaced to microcontrollers using two different protocols: SD card protocol and the SPI protocol. The SPI protocol is the most commonly used protocol and
