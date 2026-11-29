Right-click on the “uC/OS-III-Ex5” tab on the top-left of the HEW workspace as shown on Figure 8-1 and select “Set as Current Project”. A message box asks to save the modifications in the session settings. Click “No” to dismiss the message box. HEW tries to connect to the YRDKRX62N on-board J-Link, as described on Chapter 4, “Connecting to the Target” on page 717. After connecting to the target, press the “F7” key to ensure the project is built. Click “Yes” to confirm the download of the module, after the project is built. If a dialog box requests files to be located, click “Cancel” to dismiss it.

The µC/HTTPs user manual is part of the documentation package included for these examples (see Chapter 3, “µC/TCP-IP and µC/DHCPc” on page 706).

The workspace with the additional expanded group for µC/HTTPs and the webpage compared to Example #1 workspace is shown to the right. The µC/HTTPs group contains the header files since the µC/HTTPs object code library is linked through the project linker settings. Header files are needed since the application code requires definitions and declarations found in these files.

![](bbox=[0.72, 0.392, 0.85, 0.512])