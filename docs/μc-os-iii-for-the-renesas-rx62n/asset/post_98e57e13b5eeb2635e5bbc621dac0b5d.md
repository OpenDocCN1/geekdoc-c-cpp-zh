

- 7-5(7) The outputs from the FFT are complex pairs. AppFFT_Task() performs a root mean square (RMS) operation to convert the real and imaginary values into a single magnitude. There are half as many data RMS elements as a result of this operation. The execution time of the RMS calculation is measured and placed in a variable called AppFFT_RMS_Time_us, which can be displayed using µC/Probe.

- 7-5(8) The array of frequency magnitude data (i.e., AppADC_ArrayRMS[ ]) is scanned to find the largest value. This represents the dominant frequency in the input data. As the data is sampled at 512 Hz and there are 512 data values, each element in the array represents 1 Hz. Therefore, the array index equals the frequency. This value is written to variable AppFreqActual. The execution time to determine the sine wave frequency is placed in a variable called AppFFT_Freq_Time_us, which can be displayed using µC/Probe.

Finally, the ADC is restarted to sample another 512 values.

## 7-5-1 DISPLAYING THE SETPOINT AND MEASURED FREQUENCY

Once the TCP/IP address information consisting of the IP address, subnet mask and gateway address have been shown on the LCD for 10 seconds, the LCD displays the setpoint frequency of the sine wave (set by the YRDKRX62N potentiometer or µC/Probe) and the actual measured frequency (AppFreqActual).

## 7-6 SUMMARY

Renesas RX microcontrollers are great general purpose microcomputers. Devices such as the RX62N are also great in application specific roles such as motor control, thanks to peripherals like the MTU2 which can generate all the complex complimentary 3-phase PWM signals, including deadtimes with minimal CPU intervention. Add the FPU unit to the RX, complex control algorithms and signal processing tasks can easily be handled. This results in plenty of CPU performance left for HMI (Human Machine Interface) tasks, communications over Ethernet, USB etc.

A great feature of µC/OS-III is the task semaphore which makes signaling a task easy. The code is minimized because there is no need to create a semaphore to signal the task.

Like Micrium's products, Renesas' Signal Processing Library (SPL) helps to get the user up and running quickly with complex signal processing functions. The fully documented pre-built, and just as important, tested routines make integrating FFT functionality a breeze. To get the latest SPL libraries and user's manual for these libraries, go to www.renesas.com/rx.

## Web Server Example

The following project builds on previous examples by providing a popular service in embedded systems -- a web server. Using a web browser to configure an embedded system, or to read parameters from the same system, is a trend in the industry. Graphical representation of information from or to an embedded system is definitively a handy tool.

This project is similar to Example #1, as it uses mainly the same workspace. One additional module is added: µC/HTTPs (Hypertext Transfer Protocol Server).

Start the HEW and open the following workspace:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU\RX\GNUX.hews
```

![](img/ef2060a572efd7e3a5e73acf821080ba_778_0.png)

Figure 8-1 Selecting Example #5

Right-click on the “µC/OS-III-Ex5” tab on the top-left of the HEW workspace as shown on Figure 8-1 and select “Set as Current Project”. A message box asks to save the modifications in the session settings. Click “No” to dismiss the message box. HEW tries to connect to the YRDKRX62N on-board J-Link, as described on Chapter 4, “Connecting to the Target” on page 717. After connecting to the target, press the “F7” key to ensure the project is built. Click “Yes” to confirm the download of the module, after the project is built. If a dialog box requests files to be located, click “Cancel” to dismiss it.

The µC/HTTPs user manual is part of the documentation package included for these examples (see Chapter 3, “µC/TCP-IP and µC/DHCPc” on page 706).

The workspace with the additional expanded group for µC/HTTPs and the webpage compared to Example #1 workspace is shown to the right. The µC/HTTPs group contains the header files since the µC/HTTPs object code library is linked through the project linker settings. Header files are needed since the application code requires definitions and declarations found in these files.

![](img/ef2060a572efd7e3a5e73acf821080ba_779_0.png)

## 8-1 RUNNING THE PROJECT

![](img/ef2060a572efd7e3a5e73acf821080ba_780_0.png)

Once this example application starts running, LEDs #5, #8, #11, and #14 are lit to indicate the embedded target is initializing. This project uses a DHCP client to have the IP address of the demonstration board assigned automatically. If the board is connected directly to a PC, the DHCP assigns a link-local IP address to the board. If the board is connected to a router, as shown in Figure 8-2, the router's DHCP server assigns an IP address to the board. When the TCP/IP initialization is completed, LEDs #7 to #12 are lit in sequence, and the IP address is displayed in the graphical LCD. The configured IP address can be entered in a web browser address bar to load the target's webpage. For example, if the IP address displayed is 10.10.1.65, to connect to the target web server, http://10.10.1.65/ should be typed in the browser address bar.

In this project, there is no file system. In fact, the webpage and the logo are placed into flash memory. This is called a static file system. To achieve this, constant tables are used to store the files. These tables are created by the BIN2UC utility. This utility reads a binary file and converts it to a c-style array. The arrays from each converted file are placed in WEBPAGES.H. In the HTTP server initialization function, the tables are added to the static file system. The HTML page for this example and the BIN2UC utility are located in the following directory:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU\RX\uCOS-III-Ex5\Webpages
```

![](img/ef2060a572efd7e3a5e73acf821080ba_781_0.png)

Figure 8-3 Webpage from the Web Server on the Target

Figure 8-3 shows a screenshot of the webpage from the HTTP server running on the embedded target. The revision numbers for µC/OS-III and µC/TCP-IP are displayed on the web page. The YRDKRX62N demonstration board’s temperature sensor value is also displayed on the web page, both in degrees Fahrenheit and degrees Celsius.

It is also possible for the webpage to interact with the evaluation board. The two buttons on the web page control LED #15 and LED #4 on the board. Clicking on the buttons toggles the corresponding LED.

## 8-2 HOW THE EXAMPLE CODE WORKS

The code from main() in this example is identical to Example #1. AppTaskStart() differs because the HTTP server must be initialized.

```
static void AppTaskStart (void *p_arg)
{
    CPU_INT08U  i;
    CPU_INT08U  j;
    OS_ERR      err;

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    NET_ERR     net_err;
#endif

#if
    (void)&p_arg;

    BSP_Init();                                        (1)
    CPU_Init();                                        (2)
    OS_CPU_TickInit();                                 (3)

#if (OS_CFG_STAT_TASK_EN > 0u)
    OSStatTaskCPUUsageInit(&err);                      (4)
#endif

    Mem_Init();                                        (5)

#if (APP_CFG_PROBE_COM_MODULE_EN > 0u)
    AppProbe_Init();                                   (6)
#endif

    LED_On(14);                                        (7)
    LED_On(5);
    LED_On(8);
    LED_On(11);

    BSP_GraphLCD_Init();                               (8)
    AppGraphLCD_Hd();                                  (9)

#if (APP_CFG_TCPIP_MODULE_EN > 0u)
    AppTCPIP_Init(&err);                               (10)
    if (net_err == NET_ERR_NONE) {
        AppHTTPs_Init();                               (11)
    }
#endif

#ifdef CPU_CFG_INT_DIS_MEAS_EN
    CPU_IntDisMeasMaxCurReset();                       (12)
#endif
}
```

