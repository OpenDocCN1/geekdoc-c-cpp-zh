# 3.14.1.7 PCM TO WAV AND WAV TO PCM

To perform audio file conversion, such as PCM to WAV and WAV to PCM, in C, you'll need to use a library that can handle audio file I/O. One such library is libsndfile, which can read and write a variety of audio file formats.

Here's a simple example of how you might use libsndfile to convert a PCM file to a WAV file:

```
#include <stdio.h>
#include <stdlib.h>
#include <sndfile.h>

#define BUFFER_SIZE 1024

int main() {
    SF_INFO info;
    SNDFILE *input_file, *output_file;
    short buffer[BUFFER_SIZE];

    // Set the input file parameters
    info.samplerate = 44100;
    info.channels = 2;
    info.format = SF_FORMAT_RAW | SF_FORMAT_PCM_16;

    // Open the input file
    input_file = sf_open("input.pcm", SFM_READ, &info);
    if (input_file == NULL) {
```