```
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