# 3.14.1.5 WAV TO MP3 WITH LAME LIBRARY

MP3, or MPEG-1 Audio Layer III, is a coding format for digital audio. It uses lossy data compression, meaning that it discards some of the audio data to reduce the file size, while trying to keep the sound quality as high as possible. In this chapter, we will read an audio file, apply MP3 compression, and save the output to an MP3 file. We will use the LAME library, which provides a high-quality MP3 encoder. We will write a function to perform the MP3 compression:

```
#include <stdio.h>
#include <lame/lame.h>

#define SAMPLE_RATE 44100 // Sample rate in Hz
#define CHANNELS 2 // Number of audio channels
#define BIT_RATE 128 // Bit rate in kbps

int main() {
// Open the input file
FILE *infile = fopen("input.wav", "rb");
if (!infile) {
fprintf(stderr, "ERROR: Could not open input file\n");
return 1;
}

// Open the output file
FILE *outfile = fopen("output.mp3", "wb");
if (!outfile) {
fprintf(stderr, "ERROR: Could not open output file\n");
```