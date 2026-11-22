```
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

+   The main program flow is as follows:
+   1. Initialize mpg123: The `mpg123_init` function initializes the mpg123 library. If there's an error in initialization or creating a new mpg123 handle, we report it and terminate the program.
+   2. Open the MP3 file: We use `mpg123_open` to open our input MP3 file and `mpg123_getformat` to get the format of the audio data, including the sample rate, number of channels, and encoding type.
+   3. Setup output format: We prepare an `SF_INFO` structure for the output file. The sample rate and number of channels are set to match the input file, and the format is set to 16-bit PCM WAV.
+   4. Open the output WAV file: We use `sf_open` to open the output WAV file in write mode.
+   5. Allocate buffer: We set up a buffer to read data from the MP3 file. The buffer size is determined by `mpg123_outblock`, which gives the maximum block size that mpg123 can handle.
+   6. Decoding and encoding loop: We read data from the MP3 file into the buffer using `mpg123_read`. Then, we write the buffer to the output WAV file using `sf_write_raw`.