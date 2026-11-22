
### 3.14.2.5 ECHO EFFECT

An echo is a reflection of sound that arrives at the listener with a delay after the direct sound. To create an echo effect, we need to add a delayed version of the signal to the original signal. In this chapter, we will read an audio file, apply an echo effect, and save the output to a WAV file. We will use the libsndfile library for reading and writing audio files.

C:

```
#include <stdio.h>
#include <sndfile.h>
#include <math.h>
#include <stdlib.h>

#define BUFFER_SIZE 8192
#define ECHO_DELAY 0.3 // Echo delay in seconds
#define ECHO_DECAY 0.6 // Echo decay factor

int main() {
    // Open the input file
    SF_INFO sfinfo;
    SNDFILE * infile = sf_open("input.wav", SFM_READ, &sfinfo);
    if (!infile) {
        fprintf(stderr, "ERROR: Could not open input file\n");
        return 1;
    }

    // Allocate buffers to hold the audio data and the echo
    float* buffer = malloc(BUFFER_SIZE * sizeof(float));
    float* echo = calloc(BUFFER_SIZE, sizeof(float));
    if (!buffer || !echo) {
        fprintf(stderr, "ERROR: Could not allocate buffers\n");
        return 1;
    }

    // Calculate the echo delay in samples
    int delay_samples = ECHO_DELAY * sfinfo.samplerate;

    // Open the output file
    SNDFILE* outfile = sf_open("output.wav", SFM_WRITE, &sfinfo);
    if (!outfile) {
        fprintf(stderr, "ERROR: Could not open output file\n");
        return 1;
    }

    // Process the audio data
    sf_count_t frames;
    while ((frames = sf_readf_float(infile, buffer, BUFFER_SIZE / sfinfo.channels)) > 0) {
        // Apply the echo effect
        for (int i = 0; i < frames * sfinfo.channels; i++) {
            int j = (i + delay_samples) % BUFFER_SIZE;
            echo[j] = buffer[i] + ECHO_DECAY * echo[j];
            buffer[i] = echo[j];
        }
    }

    // Write the processed audio data to the output file
    sf_writef_float(outfile, buffer, frames);
}

// Clean up
sf_close(infile);
sf_close(outfile);
free(buffer);
free(echo);

return 0;
}
```

In this program, we first open the input file using the `sf_open` function from the libsndfile library. We then allocate buffers to hold the audio data and the echo. We calculate the echo delay in samples based on the sample rate of the audio file and the desired echo delay in seconds. We open the output file and start processing the audio data. For each block of audio data, we apply the echo effect by adding a decayed version of the delayed audio data to the current audio data, and write the processed audio data to the output file using the `sf_writef_float` function. We continue this process until we have processed all the audio data in the input file. Finally, we clean up by closing the input and output files and freeing the buffers. This completes the process of applying an echo effect to an audio file in C using libsndfile. The resulting audio file will have the echo effect applied to the original audio. This technique can be used to create a variety of audio effects, and is a fundamental part of many digital audio processing systems.

### 3.14.2.6 REVERB EFFECT

Reverberation, or reverb, is created when a sound or signal is reflected causing numerous reflections to build up and then decay as the sound is absorbed by the surfaces of objects in the space – which could include furniture, people, and air. This is most noticeable when the sound source stops but the reflections continue, decreasing in amplitude, until they reach zero amplitude.

In this chapter, we will read an audio file, apply a simple reverb effect, and save the output to a WAV file. We will use the libsndfile library for reading and writing audio files.

C:

```
#include <stdio.h>
#include <sndfile.h>
#include <math.h>
#include <stdlib.h>

#define BUFFER_SIZE 8192
#define REVERB_TIME 0.5 // Reverb time in seconds
#define REVERB_DECAY 0.5 // Reverb decay factor

int main() {
    // Open the input file
    SF_INFO sfinfo;
    SNDFILE* infile = sf_open("input.wav", SFM_READ, &sfinfo);
    if (!infile) {
        fprintf(stderr, "ERROR: Could not open input file\n");
        return 1;
    }

    // Allocate buffers to hold the audio data and the reverb
    float* buffer = malloc(BUFFER_SIZE * sizeof(float));
    float* reverb = calloc(BUFFER_SIZE, sizeof(float));
    if (!buffer || !reverb) {
        fprintf(stderr, "ERROR: Could not allocate buffers\n");
        return 1;
    }

    // Calculate the reverb delay in samples
    int delay_samples = REVERB_TIME * sfinfo.samplerate;

    // Open the output file
    SNDFILE* outfile = sf_open("output.wav", SFM_WRITE, &sfinfo);
    if (!outfile) {
        fprintf(stderr, "ERROR: Could not open output file\n");
        return 1;
    }

    // Process the audio data
    sf_count_t frames;
    while ((frames = sf_readf_float(infile, buffer, BUFFER_SIZE / sfinfo.channels)) > 0) {
        // Apply the reverb effect
        for (int i = 0; i < frames * sfinfo.channels; i++) {
            int j = (i + delay_samples) % BUFFER_SIZE;
            reverb[j] = buffer[i] + REVERB_DECAY * reverb[j];
            buffer[i] = reverb[j];
        }

        // Write the processed audio data to the output file
        sf_writef_float(outfile, buffer, frames);
    }

    // Clean up
    sf_close(infile);
    sf_close(outfile);
    free(buffer);
    free(reverb);

    return 0;
}
```

In this program, we first open the input file using the `sf_open` function from the libsndfile library. We then allocate buffers to hold the audio data and the reverb.

We calculate the reverb delay in samples based on the sample rate of the audio file and the desired reverb time in seconds.

We open the output file and start processing the audio data. For each block of audio data, we apply the reverb effect by adding a decayed version of the delayed audio data to the current audio data, and write the processed audio data to the output file using the `sf_writef_float` function. We continue this process until we have processed all the audio data in the input file.

Finally, we clean up by closing the input and output files and freeing the buffers.

The reverb effect can be added to an audio file in C using the libsndfile library. This process involves reading the audio file, applying the reverb effect, and saving the output to a new audio file. The resulting audio file will have the reverb effect applied to the original audio, creating a sense of space and depth.

This technique can indeed be used to create a variety of audio effects. By adjusting the parameters of the reverb effect, such as the reverb time and decay factor, different types of reverb can be achieved. These can range from a small room reverb to a large hall reverb, and everything in between.

Moreover, this technique is a fundamental part of many digital audio processing systems. Reverb is a common effect used in music production, film sound design, and other audio-related fields. By understanding how to implement reverb in C, you can gain a deeper understanding of how these systems work and how to create your own audio effects.

### 3.14.3 EXTRACTING AUDIO FEATURES WITH AUBIO LIBRARY

Audio feature extraction is a crucial part of many audio processing tasks, such as music information retrieval, speech recognition, and audio classification. In this chapter, we will read an audio file and extract some basic audio features, such as pitch, tempo, and timbre. We will use the Aubio library, which provides a variety of audio analysis functions.

C:

```
#include <stdio.h>
#include <aubio/aubio.h>

#define HOP_SIZE 512 // Hop size in samples
#define WINDOW_SIZE 1024 // Window size for FFT
#define MFCC_SIZE 13 // Number of MFCC coefficients
#define N_FILTERS 40 // Number of filters in the filterbank

int main() {
    // Open the input file
    char* filename = "input.wav";
    uint_t samplerate = 0; // Let Aubio choose the sample rate
    uint_t channels = 1; // Mono audio

    // Create an Aubio source object
    aubio_source_t* source = new_aubio_source(filename, samplerate, HOP_SIZE);
    if (!source) {
        fprintf(stderr, "ERROR: Could not create Aubio source\n");
```
