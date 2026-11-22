
```c
return 0;
}
```

In this program, we first open the input and output files and create an MP3 encoder. We set the encoder parameters to match the audio data.
We then read the audio data from the input file, encode it using the `lame_encode_buffer_interleaved` function, and write the encoded audio data to the output file. We continue this process until we have processed all the audio data in the input file.
Finally, we clean up by closing the input and output files and deleting the MP3 encoder. The resulting MP3 file will contain the compressed audio data.

## 3.14.1.6 MP3 TO WAV WITH MPG123 AND SNDFILE LIBRARY

In this chapter, we'll delve into the process of converting MP3 audio files into WAV format using the C programming language. Our implementation will take advantage of two popular open-source libraries, mpg123 and libsndfile, which respectively facilitate reading MP3 files and writing WAV files.

Before we get started, it is important to note that you need to have these libraries installed on your system and properly linked to your C project. You can download them from the following locations:

- mpg123: https://www.mpg123.de/
- libsndfile: http://www.mega-nerd.com/libsndfile/

Let's dive into the code:

C:

```c
#include <stdio.h>
#include <mpg123.h>
#include <sndfile.h>

int main() {
    mpg123_handle *mh;
    unsigned char *buffer;
    size_t buffer_size;
    size_t done;
    int err;

    int channels, encoding;
    long rate;

    sf_count_t frames;
    SF_INFO sfinfo;

    // Initialize mpg123
    err = mpg123_init();
    if(err != MPG123_OK || ((mh = mpg123_new(NULL, &err)) == NULL) {
        fprintf(stderr, "mpg123 init error: %s\n", mpg123_plain_strerror(err));
        return -1;
    }

    // Open the MP3 file
    if(mpg123_open(mh, "input.mp3") != MPG123_OK ||
        mpg123_getformat(mh, &rate, &channels, &encoding) != MPG123_OK) {
        fprintf(stderr, "Trouble with mpg123: %s\n", mpg123_strerror(mh));
        return -1;
    }

    // Setup output format
    sfinfo.samplerate = rate;
    sfinfo.channels = channels;
    sfinfo.format = SF_FORMAT_WAV | SF_FORMAT_PCM_16;

    // Open the output WAV file
    SNDFILE* outfile = sf_open("output.wav", SFM_WRITE, &sfinfo);
    if (!outfile) {
        fprintf(stderr, "Error opening output WAV file\n");
        return -1;
    }

    // Allocate buffer
    mpg123_format_none(mh);
    mpg123_format(mh, rate, channels, encoding);
    buffer_size = mpg123_outblock(mh);
    buffer = (unsigned char*) malloc(buffer_size * sizeof(unsigned char));

    // Decoding and encoding loop
    while(mpg123_read(mh, buffer, buffer_size, &done) == MPG123_OK) {
        sf_write_raw(outfile, buffer, done);
    }

    // Cleanup
    free(buffer);
    mpg123_close(mh);
    mpg123_delete(mh);
    mpg123_exit();
    sf_close(outfile);

    return 0;
}
```

This code starts with the inclusion of necessary header files for our libraries and the standard I/O library. Following the headers, we declare variables that we'll need throughout the program. These include variables for handling the MP3 file (using mpg123) and the output WAV file (using libsndfile).

- The main program flow is as follows:
  1. Initialize mpg123: The `mpg123_init` function initializes the mpg123 library. If there's an error in initialization or creating a new mpg123 handle, we report it and terminate the program.
  2. Open the MP3 file: We use `mpg123_open` to open our input MP3 file and `mpg123_getformat` to get the format of the audio data, including the sample rate, number of channels, and encoding type.
  3. Setup output format: We prepare an `SF_INFO` structure for the output file. The sample rate and number of channels are set to match the input file, and the format is set to 16-bit PCM WAV.
  4. Open the output WAV file: We use `sf_open` to open the output WAV file in write mode.
  5. Allocate buffer: We set up a buffer to read data from the MP3 file. The buffer size is determined by `mpg123_outblock`, which gives the maximum block size that mpg123 can handle.
  6. Decoding and encoding loop: We read data from the MP3 file into the buffer using `mpg123_read`. Then, we write the buffer to the output WAV file using `sf_write_raw`.
  7. Cleanup: After the conversion process, we deallocate the buffer and close the handles and libraries used.

In the next chapters, we will explore more complex audio processing tasks, such as applying filters, adjusting volume, and adding effects. But for now, you can use this simple converter as a starting point for your audio processing journey in the C language.

## 3.14.1.7 PCM TO WAV AND WAV TO PCM

To perform audio file conversion, such as PCM to WAV and WAV to PCM, in C, you'll need to use a library that can handle audio file I/O. One such library is libsndfile, which can read and write a variety of audio file formats.

Here's a simple example of how you might use libsndfile to convert a PCM file to a WAV file:

```c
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
        printf("Failed to open the file.\n");
        exit(-1);
    }

    // Set the output file parameters
    info.format = SF_FORMAT_WAV | SF_FORMAT_PCM_16;

    // Open the output file
    output_file = sf_open("output.wav", SFM_WRITE, &info);
    if (output_file == NULL) {
        printf("Failed to open the file.\n");
        exit(-1);
    }

    // Main conversion loop
    while (1) {
        sf_count_t count = sf_read_short(input_file, buffer, BUFFER_SIZE);
        if (count == 0) {
            break;
        }

        sf_write_short(output_file, buffer, count);
    }

    // Clean up
    sf_close(input_file);
    sf_close(output_file);

    return 0;
}
```

This program reads a PCM audio file, copies the audio data to a new WAV file.
For the reverse operation, WAV to PCM, you would simply swap the input and output formats:

C:

```c
// Set the input file parameters
info.samplerate = 44100;
info.channels = 2;
info.format = SF_FORMAT_WAV | SF_FORMAT_PCM_16;

// Open the input file
input_file = sf_open("input.wav", SFM_READ, &info);
if (input_file == NULL) {
    printf("Failed to open the file.\n");
    exit(-1);
}

// Set the output file parameters
info.format = SF_FORMAT_RAW | SF_FORMAT_PCM_16;

// Open the output file
output_file = sf_open("output.pcm", SFM_WRITE, &info);
if (output_file == NULL) {
    printf("Failed to open the file.\n");
    exit(-1);
}
```

Please note that you'll need to install the libsndfile library and link against it to compile this program. You can do this by including `-lsndfile` in your gcc command line.
This code is a simple example and does not include error checking. In a real-world application, you should always check the return values of functions and handle errors appropriately.

## 3.14.1.8 GETTING PROPERTIES OF WAV FILE

To get the parameters of audio files like PCM and WAV, you can use the libsndfile library in C. This library provides functions to read the properties of an audio file.

Here's a simple example of how you might use libsndfile to read the properties of a WAV file:

C:

```c
#include <stdio.h>
#include <stdlib.h>
#include <sndfile.h>

int main() {
    SF_INFO info;
    SNDFILE *file;

    // Open the file
    file = sf_open("input.wav", SFM_READ, &info);
    if (file == NULL) {
        printf("Failed to open the file.\n");
        exit(-1);
    }

    // Print the properties
    printf("Sample rate: %d\n", info.samplerate);
    printf("Channels: %d\n", info.channels);
    printf("Format: %08X\n", info.format);

    // Clean up
    sf_close(file);
    return 0;
}
```

This program opens a WAV file and prints its sample rate, number of channels, and format. The format is a bit mask that encodes both the file format and the sample format. You can use the SF_FORMAT_TYPEMASK, SF_FORMAT_SUBMASK, and SF_FORMAT_ENDMASK masks to extract the individual components of the format.

For a PCM file, you would need to know the sample rate, number of channels, and sample format in advance, as the PCM format does not include a header with this information. If you know these parameters, you can set them in the SF_INFO structure before opening the file.

Please note that you'll need to install the libsndfile library and link against it to compile this program. You can do this by including `-lsndfile` in your gcc command line.

This code is a simple example and does not include error checking. In a real-world application, you should always check the return values of functions and handle errors appropriately.
