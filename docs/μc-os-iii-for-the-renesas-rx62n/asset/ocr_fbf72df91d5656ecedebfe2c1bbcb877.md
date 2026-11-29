F7-5(7) The outputs from the FFT are complex pairs. AppFFT_Task() performs a root mean square (RMS) operation to convert the real and imaginary values into a single magnitude. There are half as many data RMS elements as a result of this operation. The execution time of the RMS calculation is measured and placed in a variable called AppFFT_RMS_Time_us, which can be displayed using µC/Probe.

F7-5(8) The array of frequency magnitude data (i.e., AppADC_ArrayRMS[ ]) is scanned to find the largest value. This represents the dominant frequency in the input data. As the data is sampled at 512 Hz and there are 512 data values, each element in the array represents 1 Hz. Therefore, the array index equals the frequency. This value is written to variable AppFreqActual. The execution time to determine the sine wave frequency is placed in a variable called AppFFT_Freq_Time_us, which can be displayed using µC/Probe.

Finally, the ADC is restarted to sample another 512 values.

# 7-5-1 DISPLAYING THE SETPOINT AND MEASURED FREQUENCY

Once the TCP/IP address information consisting of the IP address, subnet mask and gateway address have been shown on the LCD for 10 seconds, the LCD displays the setpoint frequency of the sine wave (set by the YRDKRX62N potentiometer or µC/Probe) and the actual measured frequency (AppFreqActual).