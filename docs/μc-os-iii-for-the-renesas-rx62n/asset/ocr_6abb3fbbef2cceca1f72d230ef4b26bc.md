# 9-2 RUNNING µC/PROBE

To run µC/Probe, the J-Link interface must be selected to connect to the YRDKRX62N. µC/Probe supports other interfaces, but for this example, they have been disabled.

Start µC/Probe and open the uCOS-III-Ex6-Probe.wsp workspace from the following directory:

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Ex6
```

µC/Probe may request to locate the symbol file. After the project is compiled, the symbol file uCOS-III-Ex6.x is located into the \Debug subfolder.

To start monitoring the target, select the “Application” tab and click on the µC/Probe “Run” button. The µC/Probe screen is shown in Figure 9-2. A kernel awareness tab “µC/OS-III KA” is also available in the workspace.

![](bbox=[0.305, 0.495, 0.69, 0.755])

# Figure 9-2 µC/Probe Audio Player Application Screen

+   F9-2(1) Selected song name

+   F9-2(2) Selected song index out of total songs available

+   F9-2(3) Playback status: Playing; Stopped; Paused