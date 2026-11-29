
} else if (Str_Cmp(p_tok, "TMP_C") == 0) {      /* ----- APPLICATION VALUES ----- */   (6)
   (void)Str_FmtNbr_Int32s(App_TempSensorRegCfg,
                               3,
                               DEF_NBR_BASE_DEC,
                               '0',
                               DEF_NO,
                               DEF_YES,
                               sval_buf[0]);
}
} else if (Str_Cmp(p_tok, "TMP_F") == 0) {
   (void)Str_FmtNbr_Int32s(App_TempSensorRegCfg,
                               3,
                               DEF_NBR_BASE_DEC,
                               '0',
                               DEF_NO,
                               DEF_YES,
                               sval_buf[0]);
}

if ((Str_Cmp(p_tok, "TMP_C") == 0) ||          (7)
    (Str_Cmp(p_tok, "TMP_F") == 0)) {
   App_TempSensorUpdate();
}

   return DEF_OK;
}
```

### Listing 8-5 HTTPS_ValReq()

- I8-5(1) Initializes the static storage location used to transfer the embedded target data to the HTTP server.
- I8-5(2) Points the pointer used as the return argument to the location of the storage area for the values requested.
- I8-5(3) The code retrieves the µC/OS-III version number and converts it into characters transferred to `sval_buf[]`. Upon return from this function, the HTTP server gets the characters from this location and displays them on the webpage.
- I8-5(4) The input parameter `p_tok` is used to determine which of the variables is requested by the HTTP server.
- I8-5(5) The code retrieves the µC/TCP-IP version number and converts it into characters transferred to aval_buf[].
- I8-5(6) Based on the selection of the temperature scale by p_tok, the code retrieves the value of the temperature sensor on the evaluation board, and converts it into characters transferred to aval_buf[].
- I8-5(7) If a temperature has been requested by p_tok, the temperature sensor value is updated on the next read.

The second function required by the HTTP server is HTTPS_ValRx(). This function is a callback that must be implemented in the application and should handle the POST action for every name-value pair received. This callback is used to get data from the webpage, either directly from a user input, or indirectly through other means. The following is an example of a HTML POST form, where the name of a LED is passed with a value of LED1:

```
<form action="index.html" method="POST">
<p>
<input name="LED" type="hidden" value="LED1">
<input type="submit" value="Toggle LED 1" class="bluebutton">
</p>
</form>
```

The implementation of the HTTP server callback `HTTPS_ValRx()` is described in the Listing 8-6.

```
CPU_BOOLEAN  HTTPS_ValRx( CPU_CHAR  *p_var,
                          CPU_CHAR  *p_val)
{
  CPU_INT16U   cmp_str;
  CPU_BOOLEAN  ret_val;


  ret_val = DEF_FAIL;


  cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                    (CPU_CHAR *)HTML_LED_INPUT_NAME);                                   (1)

  if (cmp_str == 0) {
      cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                        (CPU_CHAR *)HTML_LED1_TOGGLE_INPUT_VALUE);                    /* Toggle LED 1. */   (2)

      if (cmp_str == 0) {
          LED_Toggle(LED1);
          ret_val = DEF_OK;
      }
  }

  cmp_str = Str_Cmp((CPU_CHAR *)p_var,
                    (CPU_CHAR *)HTML_LED2_TOGGLE_INPUT_VALUE);                        /* Toggle LED 2. */   (3)

  if (cmp_str == 0) {
      LED_Toggle(LED2);
      ret_val = DEF_OK;
  }


  return (ret_val);
}
```

### Listing 8-6 HTTPS_ValRx()

- LS-6(1) This function is written to handle multiple inputs. The first argument *p_var determines which type of variable is entered by checking its name. In this example, the only valid name to check is 'LED'.

As a second step, the value of the HTTP POST variable is determined, since each button on the webpage selects different LEDs. The possible values of *p_val are either “LED1” or “LED2”. When “LED1” is selected, its corresponding LED is toggled by the LED_Toggle() function. The “LED1” corresponds to LED #15 on the evaluation board.

When “LED2” is selected, it is toggled by the LED_Toggle() function. The “LED2” corresponds to LED #4 on the evaluation board.

## 8-3 SUMMARY

This chapter demonstrated how easy it is to add a web server (i.e., HTTP server) to an embedded application once the TCP/IP stack is running.

A simple INDEX.HTML web page is provided as an example. Through this example, it is demonstrated how to get data to and from the embedded target.

There are a couple of important items to take away from this example:

- 1 HTTP is a very popular protocol and it allows embedded systems to offer a professional looking graphical user interface that can be accessed remotely. The use of a web server in an embedded system relieves the developer from having to develop a client-side application because powerful clients are already readily available: Internet Explorer, Safari, Firefox, Chrome, etc.
- 2 HTTP relies on the TCP (Transmission Control Protocol). TCP is a resource intensive protocol, and proper configuration and resource allocation needs to be performed to make sure the developer is able to exploit protocol benefits.

## Chapter 9 Audio Player

This example demonstrates the audio playback capabilities of the RX62N Renesas Demonstration Kit (RDK). The audio player support files in Waveform Audio File Format (WAVE, .wav) and ADPCM files (.dat) converted using the ADPCM Tool provided by Renesas. The audio files are accessed from the microSD card slot located on the Demonstration Kit. A microSD card is not provided with the YRDKRX62N Kit; therefore, one must be obtained in order to run the example application.

The audio files can be uploaded into the microSD card using the Trivial File Transfer Protocol (TFTP) through an Ethernet connection or, the files can be written to the microSD using a PC that is equipped with a microSD card reader or using a microSD adapter.

This example demonstrates the following:

- Audio playback using PWM output
- PWM update offloaded using the Data Transfer Controller (DTC)
- ADPCM decompression for audio playback
- Reading/writing contents onto the microSD card using µC/FS
- µC/FTFPS access to the microSD card media
- Use of Renesas Electronics Corporate (REC) ADPCM Library

µC/FS is Micrium's File System and is provided as a linkable library. The library has been purposely limited to only provide the functions and features needed to run this example.

This chapter contains a major portion of material provided in Renesas’ application note “Subatomic Particle Board (SPB) ADPCM Audio Solution” and is used with permission from Renesas Electronics America (REA). REA provided the ADPCM library which is used in this example application and can also be freely used in other applications.

### 9-1 RUNNING THE PROJECT

Start HEW and open the following workspace:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNUX\GNURX.hws
```

Right click on "uCOS-III-Ex6" at the top left of the HEW workspace as shown on Figure 9-1 and select "Set as Current Project". If a message box asks to save the modifications in the session settings, click "No" to dismiss the message box. This example project has been saved in the DefaultSession configuration (not connected to the board). To connect to the target, the J-Link configuration needs to be selected for the debug session. In the upper right corner of the HEW application window, a pull down box is labeled DefaultSession. Click on the pull down box and select JLink as the debug target. A message box shows up to save the modifications to the current debug session. Click on the "Yes" button to confirm.

HEW attempts to connect to the YRDKRX62N on-board J-Link debugger, as described in section 4-1 "Connecting to the Target" on page 717. After connecting to the target, press the "F7" key to ensure the project is built. Click "Yes" to confirm the download of the module, after the project is built. If a dialog box requests files to be located, click "Cancel" to dismiss it.

The J-Link debug session configuration is setup to automatically download the executable code for Example #6 to the YRDKRX62N evaluation board after every build. To manually force the download of the executable code to the target. From the pull down menu "Debug" select "Download Modules" then click on "All Download Modules". Finally, click on the Reset/Go button in HEW as shown on Figure 9-1, or press the "Shift"+"F5" key.

![](img/ef2060a572efd7e3a5e73acf821080ba_799_0.png)

Figure 9-1 Running the Example
