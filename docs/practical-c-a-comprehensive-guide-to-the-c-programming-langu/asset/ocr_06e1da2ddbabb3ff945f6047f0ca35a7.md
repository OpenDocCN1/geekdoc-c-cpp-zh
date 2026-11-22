```
```c
// Read, normalize and encode the audio data
totalFrames = sfinfo.frames * sfinfo.channels;
while (totalFrames > 0) {
    sf_count_t frames = sf_read_float(infile, buffer, BUFFER_SIZE < totalFrames ?
        BUFFER_SIZE : totalFrames);

// Separate and normalize the audio data
for (int i = 0; i < frames; i++) {
    short int sample = (short int) (buffer[i] / max * 32767); // Normalize

    if (sfinfo.channels == 2) {
        // For stereo audio, separate the channels
        if (i % 2 == 0) {
            obuffer_left[i / 2] = sample;
        } else {
            obuffer_right[i / 2] = sample;
        }
    } else {
        // For mono audio
        obuffer_left[i] = sample;
    }
}

// Encode to MP3
int wrote;
if (sfinfo.channels == 2) {
    wrote = lame_encode_buffer(lame, obuffer_left, obuffer_right, frames / 2, mp3buf,
        BUFFER_SIZE);
} else {
    wrote = lame_encode_buffer(lame, obuffer_left, NULL, frames, mp3buf, BUFFER_SIZE);
}

// Check for errors
if (wrote < 0) {
    fprintf(stderr, "ERROR: Could not encode to MP3\n");
    break;
}
}
```
```