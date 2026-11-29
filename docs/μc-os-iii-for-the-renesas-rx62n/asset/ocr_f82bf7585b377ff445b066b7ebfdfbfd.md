+   19-5(1) The audio buffer associated with the DTC transfer complete is the head of the audio buffer queue.

+   19-5(2) If there is more than one element in the audio buffer queue, the next buffer in the audio buffer queue must be prepared to be transferred by the DTC.

+   19-5(3) The DTC is initialized with the next element from the audio buffer queue.

+   19-5(4) The DTC interrupt is acknowledged activating the next transfer.

+   19-5(5) If there is only one element in the audio buffer queue, the queue is cleared and the audio stream buffering is enabled.

+   19-5(6) If the audio stream state is set to the 'closing' state, the state is changed to 'closed' and the 'Stream Close Signal' semaphore is posted.

+   19-5(7) The DTC is disabled.

+   19-5(8) The audio buffer associated with the DTC transfer complete is returned to the free audio buffer pool by calling the AudioBuf_Abort().

# 9-14 SUMMARY

The RX62N is great in application-specific roles such as audio playback, thanks to peripherals like the MTU and DTC. The MTU generates PWM waveforms used for the audio output, thus avoiding the need for a Digital to Analog Converter (DAC). The DTC allows transferring data from memory to peripheral and vice-versa without CPU intervention, thus reducing the overhead these operations would otherwise impose onto the application.

The Renesas Electronics Corporation (REC) ADPCM library helps users get up and running quickly in applications such as the one provided in this example. The use of ADPCM in this audio player application demonstrates the advantages of compression for reducing communication bandwidth and space required for storage.

There are several interesting Digital Signal Processing exercises that could expand this example application even further: