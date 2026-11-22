```
```c
return 1;
}

// Read the audio data into the buffer
sf_count_t num_read = sf_read_float(infile, buffer, num_samples);
if (num_read != num_samples) {
    fprintf(stderr, "ERROR: Could not read audio data\n");
    return 1;
}

// Close the input file
sf_close(infile);

// Reverse the audio data
for (int i = 0; i < num_samples / 2; i++) {
    float temp = buffer[i];
    buffer[i] = buffer[num_samples - i - 1];
    buffer[num_samples - i - 1] = temp;
}

// Open the output file
SNDFILE* outfile = sf_open("output.wav", SFM_WRITE, &sfinfo);
if (!outfile) {
    fprintf(stderr, "ERROR: Could not open output file\n");
    return 1;
}

// Write the reversed audio data to the output file
sf_count_t num_written = sf_write_float(outfile, buffer, num_samples);
if (num_written != num_samples) {
    fprintf(stderr, "ERROR: Could not write audio data\n");
    return 1;
}

// Close the output file
sf_close(outfile);
```
```