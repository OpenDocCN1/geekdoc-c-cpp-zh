
## 3.13.18.2 CREATING A 3D SPHERE AS STL IN PLAIN C

Before diving into the code, it's essential to understand the basics of the STL (Stereolithography) file format and how a 3D sphere is represented in this format. An STL file contains the details of a 3D model in the form of multiple triangles, or facets, each represented by three vertices and a normal vector. A 3D sphere can be represented as a collection of these triangular facets.

Now, let's look at how to create a 3D sphere and store it in an STL file using the C programming language.

```
#include <stdio.h>
#include <math.h>

typedef struct {
    float x, y, z;
} Vertex;

typedef struct {
    Vertex normal;
    Vertex v1, v2, v3;
} Facet;

void writeFacet(FILE *f, Facet facet) {
    fwrite(&facet, sizeof(Facet), 1, f);
    unsigned short attr = 0;
    fwrite(&attr, sizeof(unsigned short), 1, f);
}

int main() {
    FILE *f = fopen("sphere.stl", "wb");

    char header[80] = "3D Sphere";
    fwrite(header, sizeof(char), 80, f);

    unsigned int numFacets = 0; // This will be updated later
    fwrite(&numFacets, sizeof(unsigned int), 1, f);

    int radius = 50; // radius of the sphere
    int segments = 100; // number of segments
    Facet facet;

    for (int i = 0; i < segments; i++) {
    for (int j = 0; j < segments; j++) {
        float theta1 = i * (2.0f * M_PI / segments);
        float theta2 = (i + 1) * (2.0f * M_PI / segments);
        float phi1 = j * (M_PI / segments);
        float phi2 = (j + 1) * (M_PI / segments);

        facet.v1.x = radius * sinf(phi1) * cosf(theta1);
        facet.v1.y = radius * sinf(phi1) * sinf(theta1);
        facet.v1.z = radius * cosf(phi1);

        facet.v2.x = radius * sinf(phi2) * cosf(theta2);
        facet.v2.y = radius * sinf(phi2) * sinf(theta2);
        facet.v2.z = radius * cosf(phi2);

        facet.v3.x = radius * sinf(phi2) * cosf(theta1);
        facet.v3.y = radius * sinf(phi2) * sinf(theta1);
        facet.v3.z = radius * cosf(phi2);

        // Assuming a unit sphere for simplicity. For an actual sphere, the normal would need to be calculated.
        facet.normal = facet.v1;

        writeFacet(f, facet);
        numFacets++;

        facet.v2 = facet.v1;

        facet.v1.x = radius * sin(phi1) * cos(theta2);
        facet.v1.y = radius * sin(phi1) * sin(theta2);
        facet.v1.z = radius * cos(phi1);

        facet.normal = facet.v1;

        writeFacet(f, facet);
        numFacets++;
    }
}

// Update the number of facets
fseek(f, 80, SEEK_SET);
fwrite(&numFacets, sizeof(unsigned int), 1, f);

fclose(f);

return 0;
}
```

In this example, we first define the structures for a vertex and a facet. Then we define a helper function to write a facet to a file. In the main function, we create a file and initialize it with a header and a placeholder for the number of facets.

We then iterate over the number of segments to calculate the vertices for each facet based on the spherical coordinates and write each facet to the file. After writing all the facets, we go back to the start of the file and update the number of facets.

This is a simple example of how to create an STL file representing a 3D sphere. In a more complex scenario, you might need to calculate the normal vector based on the vertices and handle other details like texture and color (if supported by your STL variant).

## 3.14 AUDIO FILES

### PCM (Pulse Code Modulation)

PCM is a method used to digitally represent analog signals. In the context of audio, it is the standard form for digital audio in computers and various Blu-ray, DVD and CD formats, as well as other uses such as digital telephone systems. A PCM stream is a digital representation of an analog signal where the magnitude of the signal is sampled regularly at uniform intervals, then quantized to a series of symbols in a digital code. PCM data is raw, uncompressed, and lossless, but it also requires a lot of storage space.

### WAV (Waveform Audio File Format)

WAV is a common file format for storing an audio bitstream on PCs. It is an application of the Resource Interchange File Format (RIFF) method for storing data in "chunks", and thus is also close to the 8SVX and the AIFF format used on Amiga and Macintosh computers, respectively. It is the main format used on Windows systems for raw and typically uncompressed audio. The usual bitstream encoding is the linear pulse-code modulation (LPCM) format.

### AAC (Advanced Audio Coding)

AAC is an audio coding standard for lossy digital audio compression. Designed to be the successor of the MP3 format, AAC generally achieves higher sound quality than MP3 at the same bit rate. AAC has been standardized by ISO and IEC, as part of the MPEG-2 and MPEG-4 specifications. AAC is the default or standard audio format for iPhone, iPod, iPad, Nintendo DSi, Nintendo 3DS, iTunes, DivX Plus Web Player, PlayStation 3 and various Nokia Series 40 phones, among others.

### FLAC (Free Lossless Audio Codec)

FLAC is an audio coding format for lossless compression of digital audio, developed by the Xiph.Org Foundation, and is also the name of the free software project producing the FLAC tools, the reference software package that includes a codec implementation. Digital audio compressed by FLAC's algorithm can typically be reduced to 50–60% of its original size and decompress to an identical copy of the original audio data.

### MP3

MP3 (MPEG-1 Audio Layer III or MPEG-2 Audio Layer III) is a coding format for digital audio developed largely by the Fraunhofer Society in Germany, with support from other digital scientists in the US and elsewhere. Originally defined as the third audio format of the MPEG-1 standard, it was retained and further extended—defining additional bit-rates and support for more audio channels—as the third audio format of the subsequent MPEG-2 standard. MP3 (or mp3) as a file format commonly designates files containing an elementary stream of MPEG-1 Audio or MPEG-2 Audio encoded data, without other complexities of the MP3 standard. It is a widely adopted audio format recognized for its compression efficiency and wide support across different devices.

### 3.14.1 CONVERTING AUDIO FILES

### 3.14.1.2 WAV TO FLAC WITH LIBFLAC LIBRARY

FLAC, or Free Lossless Audio Codec, is an audio coding format for lossless compression of digital audio. In this chapter, we will read an audio file, apply FLAC compression, and save the output to a FLAC file. We will use the FLAC library, which provides a simple and effective FLAC compression algorithm.

C:

```
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <FLAC/stream_encoder.h>

typedef struct {
    uint16_t audioFormat;
    uint16_t numChannels;
    uint32_t sampleRate;
    uint32_t byteRate;
    uint16_t blockAlign;
    uint16_t bitsPerSample;
} WavHeader;

// A function to read the WAV header
WavHeader readWavHeader(FILE* file) {
    WavHeader header;
    fseek(file, 20, SEEK_SET);
    fread(&header.audioFormat, sizeof(header.audioFormat), 1, file);
    fread(&header.numChannels, sizeof(header.numChannels), 1, file);
    fread(&header.sampleRate, sizeof(header.sampleRate), 1, file);
    fread(&header.byteRate, sizeof(header.byteRate), 1, file);
    fread(&header.blockAlign, sizeof(header.blockAlign), 1, file);
    fread(&header.bitsPerSample, sizeof(header.bitsPerSample), 1, file);
    return header;
}

int main() {
// Open the input file
FILE* infile = fopen("sound.wav", "rb");
if (!infile) {
fprintf(stderr, "ERROR: Could not open input file\n");
return 1;
}

// Read the WAV header
WavHeader header = readWavHeader(infile);
if (header.audioFormat != 1) { // 1 = PCM
fprintf(stderr, "ERROR: Unsupported audio format\n");
return 1;
}

// Skip the WAV header
fseek(infile, 44, SEEK_SET);

// Create a FLAC encoder
FLAC__StreamEncoder* encoder = FLAC__stream_encoder_new();
if (!encoder) {
fprintf(stderr, "ERROR: Could not create FLAC encoder\n");
return 1;
}

// Set the encoder parameters
FLAC__stream_encoder_set_sample_rate(encoder, header.sampleRate);
FLAC__stream_encoder_set_channels(encoder, header.numChannels);
FLAC__stream_encoder_set_bits_per_sample(encoder, header.bitsPerSample);
```
