# # 8-1 RUNNING THE PROJECT

![](bbox=[0.25, 0.205, 0.75, 0.495])

Once this example application starts running, LEDs #5, #8, #11, and #14 are lit to indicate the embedded target is initializing. This project uses a DHCP client to have the IP address of the demonstration board assigned automatically. If the board is connected directly to a PC, the DHCP assigns a link-local IP address to the board. If the board is connected to a router, as shown in Figure 8-2, the router's DHCP server assigns an IP address to the board. When the TCP/IP initialization is completed, LEDs #7 to #12 are lit in sequence, and the IP address is displayed in the graphical LCD. The configured IP address can be entered in a web browser address bar to load the target's webpage. For example, if the IP address displayed is 10.10.1.65, to connect to the target web server, http://10.10.1.65/ should be typed in the browser address bar.

In this project, there is no file system. In fact, the webpage and the logo are placed into flash memory. This is called a static file system. To achieve this, constant tables are used to store the files. These tables are created by the BIN2UC utility. This utility reads a binary file and converts it to a c-style array. The arrays from each converted file are placed in WEBPAGES.H. In the HTTP server initialization function, the tables are added to the static file system. The HTML page for this example and the BIN2UC utility are located in the following directory:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNURX\uCOS-III-Ex5\Webpages
```