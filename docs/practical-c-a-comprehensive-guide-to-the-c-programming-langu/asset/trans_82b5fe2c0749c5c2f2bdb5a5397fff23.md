

fprintf(stderr, "ERROR: Could not open output file\n");
return 1;
}

// Apply amplitude compression to the audio data
float buffer[BUFFER_SIZE];
sf_count_t frames;
while ((frames = sf_read_float(infile, buffer, BUFFER_SIZE)) > 0) {
    // Apply compression
    for (int i = 0; i < frames; i++) {
        float magnitude = fabs(buffer[i]);
        if (magnitude > THRESHOLD) {
            float db = log10(magnitude);
            float compressed_db = THRESHOLD + (db - THRESHOLD) / RATIO;
            buffer[i] = copysign(pow(10, compressed_db), buffer[i]);
        }
    }
}

// Write the compressed audio data to the output file
sf_write_float(outfile, buffer, frames);
}

// Clean up
sf_close(infile);
sf_close(outfile);

return 0;
}

在这个程序中，我们首先使用 libsndfile 库中的 `sf_open` 函数打开输入和输出文件。然后进入一个循环，使用 `sf_read_float` 函数将输入文件中的音频数据读入缓冲区。我们通过检查缓冲区中每个样本的幅度（绝对值）是否超过某个阈值，对其应用幅度压缩。如果超过，我们使用指定的比率压缩其分贝值并更新样本值。然后我们使用 `sf_write_float` 函数将压缩后的音频数据写入输出文件。我们继续此过程，直到处理完输入文件中的所有音频数据。最后，我们使用 `sf_close` 函数关闭输入和输出文件。

### 3.14.2.3 音频反转

音频反转是音频处理中用于反转音频信号的一种技术，使其倒放。这在各种情况下都很有用，例如当你想要创建特殊效果或分析音频信号时。在本章中，我们将读取一个音频文件，应用音频反转，并将输出保存到 WAV 文件。为此，我们将使用 libsndfile 库来读取和写入音频文件。

C:

```c
#include <stdio.h>
#include <sndfile.h>
#include <math.h>
#include <stdlib.h>

#define BUFFER_SIZE 8192

int main() {
    // Open the input file
    SF_INFO sfinfo;
    SNDFILE* infile = sf_open("input.wav", SFM_READ, &sfinfo);
    if (!infile) {
        fprintf(stderr, "ERROR: Could not open input file\n");
        return 1;
    }

    // Allocate a buffer to hold the entire audio data
    sf_count_t num_samples = sfinfo.frames * sfinfo.channels;
    float* buffer = malloc(num_samples * sizeof(float));
    if (!buffer) {
        fprintf(stderr, "ERROR: Could not allocate buffer\n");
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

    // Free the buffer
    free(buffer);

    return 0;
}
```

在这个程序中，我们首先使用 libsndfile 库中的 `sf_open` 函数打开输入文件。然后分配一个缓冲区来保存整个音频数据。我们使用 `sf_read_float` 函数将音频数据读入缓冲区，并关闭输入文件。

然后我们通过将缓冲区中的每个样本与缓冲区末尾的对应样本进行交换来反转音频数据。这是在一个运行次数为缓冲区中样本数一半的循环中完成的。

反转音频数据后，我们打开输出文件，并使用 `sf_write_float` 函数将反转后的音频数据写入其中。然后我们关闭输出文件并释放缓冲区。

这完成了使用 libsndfile 在 C 中对音频文件应用音频反转的过程。生成的音频文件将与原始文件具有相同的内容，但会倒放播放。这种技术可用于创建各种音频效果，并且是许多数字音频处理系统的基本组成部分。

### 3.14.2.4 音频混合

音频混合是将多个声音信号合并到一个或多个声道中的过程。在本章中，我们将读取两个音频文件，将它们混合在一起，并将输出保存到 WAV 文件。为此，我们将使用 libsndfile 库来读取和写入音频文件。

C:

```c
#include <stdio.h>
#include <sndfile.h>
#include <math.h>
#include <stdlib.h>

#define BUFFER_SIZE 8192

int main() {
    // Open the input files
    SF_INFO sfinfo1, sfinfo2;
    SNDFILE* infile1 = sf_open("summer-walk-152722.wav", SFM_READ, &sfinfo1);
    SNDFILE* infile2 = sf_open("input.wav", SFM_READ, &sfinfo2);
    if (!infile1 || !infile2) {
        fprintf(stderr, "ERROR: Could not open input files\n");
        return 1;
    }

    // Check if the audio files have the same sample rate and number of channels
    if (sfinfo1.samplerate != sfinfo2.samplerate || sfinfo1.channels != sfinfo2.channels) {
        fprintf(stderr, "ERROR: Input files must have the same sample rate and number of channels\n");
        return 1;
    }

    // Allocate buffers to hold the audio data
    float* buffer1 = malloc(BUFFER_SIZE * sizeof(float));
    float* buffer2 = malloc(BUFFER_SIZE * sizeof(float));
    if (!buffer1 || !buffer2) {
        fprintf(stderr, "ERROR: Could not allocate buffers\n");
        return 1;
    }

    // Open the output file
    SNDFILE* outfile = sf_open("output.wav", SFM_WRITE, &sfinfo1);
    if (!outfile) {
        fprintf(stderr, "ERROR: Could not open output file\n");
        return 1;
    }

    // Process the audio data
    sf_count_t frames;
    while ((frames = sf_readf_float(infile1, buffer1, BUFFER_SIZE / sfinfo1.channels)) > 0) {
        sf_readf_float(infile2, buffer2, frames);

        // Mix the audio data
        for (int i = 0; i < frames * sfinfo1.channels; i++) {
            buffer1[i] = (buffer1[i] + buffer2[i]) / 2;
        }

        // Write the mixed audio data to the output file
        sf_writef_float(outfile, buffer1, frames);
    }

    // Clean up
    sf_close(infile1);
    sf_close(infile2);
    sf_close(outfile);
    free(buffer1);
    free(buffer2);

    return 0;
}
```

在这个程序中，我们首先使用 libsndfile 库中的 `sf_open` 函数打开输入文件。然后分配缓冲区来保存音频数据。我们打开输出文件并开始处理音频数据。对于每个音频数据块，我们从两个输入文件中读取相同数量的数据，通过对相应样本求平均值来混合音频数据，并使用 `sf_writef_float` 函数将混合后的音频数据写入输出文件。我们继续此过程，直到处理完输入文件中的所有音频数据。

最后，我们通过关闭输入和输出文件并释放缓冲区来进行清理。

这完成了使用 libsndfile 在 C 中混合两个音频文件的过程。生成的音频文件将具有原始音频文件的组合声音。这种技术可用于创建各种音频效果，并且是许多数字音频处理系统的基本组成部分。

需要注意的是，此处使用的混合过程是对音频样本的简单平均。这可能并不总是最佳方法，尤其是在处理音量或动态范围不同的音频文件时。在这种情况下，可能需要更复杂的混合技术，例如在混合前调整每个音频文件的增益，或使用动态范围压缩来防止削波。

此外，此示例假设输入音频文件具有相同的采样率和声道数。如果不是这种情况，您需要执行采样率转换和/或声道混合，以确保音频文件可以正确混合在一起。

在现实世界中，音频混合通常是一个复杂的过程，不仅涉及合并音频信号，还涉及调整它们的相对音量、均衡、声像定位以及其他方面，以实现所需的声音。然而，本示例中演示的合并音频信号的基本概念是该过程的基本组成部分。

