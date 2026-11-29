+   - SamplePerSec is the number of samples per seconds at which each channel should be played.
+   - AvgBytesPerSec is the average number of bytes per second at which the waveform should be transferred.
+   - BlockAlign is the block alignment (in bytes) of the waveform data.

F9-12(3) The data chunk contains the actual sound coded based on the format chunk fields.

# 9-7 PULSE CODE MODULATION COMPRESSION

Why use compression? Compression is used to save memory space and communication bandwidth, especially within embedded systems where both of these resources are of great value. Before describing the example, some background on different types of Pulse Code Modulation (PCM) compression is covered. In particular, this example uses Adaptive Differential Pulse Code Modulation (ADPCM) compression, but a quick overview of standard PCM and Differential Pulse Code Modulation (DPCM) compression is also covered.

# 9-8 PULSE CODE MODULATION (PCM)

Pulse Code Modulation is very straightforward. Each sample is coded "in itself" with its numerical value, with no relation to, or dependence on the previous or following sample values. In other words, PCM contains an actual value corresponding to the analog signal it is meant to reproduce.

# 9-9 DIFFERENTIAL PULSE CODE MODULATION (DPCM)

If the last audio output value is saved, then it is only necessary to save the difference in output from the last sample. With the simplest type of DPCM encoding, the next value of the audio signal is simply an offset of the current value. Since only the difference between the prediction and the actual sample needs to be saved, less data needs to be saved.