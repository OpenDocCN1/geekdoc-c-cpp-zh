```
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
```