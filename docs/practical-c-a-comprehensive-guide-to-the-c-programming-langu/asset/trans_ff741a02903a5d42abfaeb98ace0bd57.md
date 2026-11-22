

### 3.14.2.5 回声效果

回声是指在直达声音之后，带有延迟到达听众处的声音反射。要创建回声效果，我们需要将信号的延迟版本添加到原始信号中。在本章中，我们将读取一个音频文件，应用回声效果，并将输出保存到 WAV 文件。我们将使用 libsndfile 库来读取和写入音频文件。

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

在这个程序中，我们首先使用 libsndfile 库中的 `sf_open` 函数打开输入文件。然后我们分配缓冲区来保存音频数据和回声。我们根据音频文件的采样率和所需的回声延迟时间（秒）计算以采样为单位的回声延迟。我们打开输出文件并开始处理音频数据。对于每个音频数据块，我们通过将延迟音频数据的衰减版本添加到当前音频数据中来应用回声效果，并使用 `sf_writef_float` 函数将处理后的音频数据写入输出文件。我们继续此过程，直到处理完输入文件中的所有音频数据。最后，我们通过关闭输入和输出文件并释放缓冲区来进行清理。这完成了使用 libsndfile 在 C 中为音频文件应用回声效果的过程。生成的音频文件将对原始音频应用回声效果。此技术可用于创建各种音频效果，并且是许多数字音频处理系统的基本组成部分。

### 3.14.2.6 混响效果

混响，或称 reverb，是当声音或信号被反射，导致大量反射叠加，然后随着声音被空间中物体表面（可能包括家具、人和空气）吸收而衰减时产生的。当声源停止但反射继续、振幅降低直至达到零振幅时，这种现象最为明显。

在本章中，我们将读取一个音频文件，应用一个简单的混响效果，并将输出保存到 WAV 文件。我们将使用 libsndfile 库来读取和写入音频文件。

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

在这个程序中，我们首先使用 libsndfile 库中的 `sf_open` 函数打开输入文件。然后我们分配缓冲区来保存音频数据和混响。

我们根据音频文件的采样率和所需的混响时间（秒）计算以采样为单位的混响延迟。

我们打开输出文件并开始处理音频数据。对于每个音频数据块，我们通过将延迟音频数据的衰减版本添加到当前音频数据中来应用混响效果，并使用 `sf_writef_float` 函数将处理后的音频数据写入输出文件。我们继续此过程，直到处理完输入文件中的所有音频数据。

最后，我们通过关闭输入和输出文件并释放缓冲区来进行清理。

可以使用 libsndfile 库在 C 中为音频文件添加混响效果。此过程涉及读取音频文件、应用混响效果，并将输出保存到新的音频文件。生成的音频文件将对原始音频应用混响效果，营造出空间感和深度感。

此技术确实可以用于创建各种音频效果。通过调整混响效果的参数，例如混响时间和衰减系数，可以实现不同类型的混响。这些混响可以从小房间混响到大音乐厅混响，以及两者之间的各种类型。

此外，此技术是许多数字音频处理系统的基本组成部分。混响是音乐制作、电影音响设计及其他音频相关领域中常用的效果。通过了解如何在 C 中实现混响，你可以更深入地了解这些系统的工作原理以及如何创建自己的音频效果。

### 3.14.3 使用 Aubio 库提取音频特征

音频特征提取是许多音频处理任务（例如音乐信息检索、语音识别和音频分类）中至关重要的一部分。在本章中，我们将读取一个音频文件并提取一些基本音频特征，例如音高、节奏和音色。我们将使用 Aubio 库，该库提供多种音频分析函数。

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

