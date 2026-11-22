```
```c
lame_set_num_channels(lame, sfinfo.channels); // Set the number of channels
lame_set_in_samplerate(lame, sfinfo.samplerate);
lame_set_VBR(lame, vbr_default);
lame_init_params(lame);

// Open the output file
FILE* outfile = fopen("output.mp3", "wb");
if (!outfile) {
    fprintf(stderr, "ERROR: Could not open output file\n");
    return 1;
}

// Buffer for MP3 data
unsigned char mp3buf[BUFFER_SIZE];

// Buffer for the audio data
float buffer[BUFFER_SIZE];
short int outbuffer_left[BUFFER_SIZE];
short int outbuffer_right[BUFFER_SIZE];

// Find the maximum absolute sample value for normalization
sf_count_t totalFrames = sfinfo.frames * sfinfo.channels;
float max = 0;
while (totalFrames > 0) {
    sf_count_t frames = sf_read_float(infile, buffer, BUFFER_SIZE < totalFrames ? BUFFER_SIZE : totalFrames);
    for (int i = 0; i < frames; +++) {
        if (fabs(buffer[i]) > max) {
            max = fabs(buffer[i]);
        }
    }
    totalFrames -= frames;
}

// Rewind the input file to start reading again
sf_seek(infile, 0, SEEK_SET);
```
```