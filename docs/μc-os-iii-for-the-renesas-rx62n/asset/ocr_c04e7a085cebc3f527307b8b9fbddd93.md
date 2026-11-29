![](bbox=[0.1, 0.16, 0.88, 0.53])

Figure 9-10 Connecting the Evaluation Board to a Router

# 9-5 UPDATING THE microSD CARD

To upload songs to the SD card over Ethernet, the evaluation board must be connected to a router or directly to a PC. The Trivial File Transfer Protocol (TFTP) service is used to upload the files to the target. In order to transfer the files to the demonstration board, the board's IP address must be known. The IP address of the board is displayed on the graphical LCD when you press the SW1 and SW3 switches simultaneously.

The Trivial File Transfer Protocol (TFTP) service is available as soon as the application is successfully initialized. The performance of the transfers range from 80 kbps to 320 kbps, depending on the target CPU load. The file transfers can happen while audio playback is performed. In this case, given the media throughput being shared between playback and upload, playback may be affected depending on the characteristics of the audio file.