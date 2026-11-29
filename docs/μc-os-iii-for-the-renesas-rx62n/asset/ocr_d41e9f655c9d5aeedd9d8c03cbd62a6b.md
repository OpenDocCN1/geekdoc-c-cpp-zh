L8-1(10) AppTCPIP_Init() is called to initialize all the necessary TCP/IP stack services needed by this application. Specifically, the µC/TCP-IP stack is used in conjunction with µC/DHCPc in order to use µC/Probe through this interface. More details on TCP/IP stack services are described in the subsequent chapters.

L8-1(11) AppHTTPS_Init() initializes the HTTP server. See Listing 8-4 for a description of AppHTTPS_Init().

L8-1(12) CPU_IntDisMeasMaxCurReset() is called to reset the interrupt disable time measurement feature of the µC/CPU module. This is done to not consider initialization code in the measurement of maximum interrupt disable time.

L8-1(13) All LEDs are turned off;

L8-1(14) This task turns on and off LEDs #7 to #12 in sequence, and then the sequence is reversed.

AppTaskStart() calls AppTCPIP_Init() to initialize and start the TCP/IP stack. This function is shown in Listing 8-2.

```
static void AppTCPIP_Init (NET_ERR *perr)
{
    NET_IF_NBR   if_nbr;
    CPU_BOOLEAN  link_state;

*perr = NET_INIT;                           (1)

if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>        (2)
    return;
}

if_nbr = NetIF_Add((void   *)&NetIF_API_Ether,   (3)
                   (void   *)&NetIF_API_Controller, (4)
                   (void   *)&NetIF_BSP_Controller, (5)
                   (void   *)&NetIF_Dev_CFG_Controller, (6)
                   (void   *)&NetIF_API_Controller, (7)
                   (void   *)&NetIF_Phy_CFG_Controller, (8)
                   (NET_ERR *)perr);                           (9)

if (*perr != NET_IF_ERR_NONE) {
    <display error on graphical LCD>
    return;
}
}
```