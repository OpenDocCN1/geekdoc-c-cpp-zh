

```c
return 0;
}
```

在这个程序中，我们首先打开输入和输出文件并创建一个 MP3 编码器。我们设置编码器参数以匹配音频数据。
然后我们从输入文件读取音频数据，使用 `lame_encode_buffer_interleaved` 函数对其进行编码，并将编码后的音频数据写入输出文件。我们继续此过程，直到处理完输入文件中的所有音频数据。
最后，我们通过关闭输入和输出文件并删除 MP3 编码器来清理。生成的 MP3 文件将包含压缩后的音频数据。

## 3.14.1.6 使用 MPG123 和 SNDFILE 库将 MP3 转换为 WAV

在本章中，我们将使用 C 编程语言深入探讨将 MP3 音频文件转换为 WAV 格式的过程。我们的实现将利用两个流行的开源库，mpg123 和 libsndfile，它们分别用于读取 MP3 文件和写入 WAV 文件。

在开始之前，需要注意的是，您需要在系统上安装这些库，并将其正确链接到 C 项目中。您可以从以下位置下载它们：

- mpg123: https://www.mpg123.de/
- libsndfile: http://www.mega-nerd.com/libsndfile/

让我们深入代码：

C：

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

这段代码首先包含了我们库和标准 I/O 库所需的头文件。在头文件之后，我们声明了在整个程序中需要用到的变量。这些变量包括用于处理 MP3 文件（使用 mpg123）和输出 WAV 文件（使用 libsndfile）的变量。

- 主程序流程如下：
  1. 初始化 mpg123：`mpg123_init` 函数初始化 mpg123 库。如果初始化或创建新的 mpg123 句柄时出错，我们会报告错误并终止程序。
  2. 打开 MP3 文件：我们使用 `mpg123_open` 打开输入 MP3 文件，并使用 `mpg123_getformat` 获取音频数据的格式，包括采样率、声道数和编码类型。
  3. 设置输出格式：我们为输出文件准备一个 `SF_INFO` 结构体。采样率和声道数设置为与输入文件匹配，格式设置为 16 位 PCM WAV。
  4. 打开输出 WAV 文件：我们使用 `sf_open` 以写入模式打开输出 WAV 文件。
  5. 分配缓冲区：我们设置一个缓冲区来从 MP3 文件读取数据。缓冲区大小由 `mpg123_outblock` 决定，它给出了 mpg123 可以处理的最大块大小。
  6. 解码和编码循环：我们使用 `mpg123_read` 将 MP3 文件中的数据读入缓冲区。然后，我们使用 `sf_write_raw` 将缓冲区写入输出 WAV 文件。
  7. 清理：转换过程完成后，我们释放缓冲区并关闭使用的句柄和库。

在接下来的章节中，我们将探索更复杂的音频处理任务，例如应用滤波器、调整音量和添加效果。但目前，您可以使用这个简单的转换器作为在 C 语言中进行音频处理之旅的起点。

## 3.14.1.7 PCM 转 WAV 和 WAV 转 PCM

要在 C 中执行音频文件转换，例如 PCM 转 WAV 和 WAV 转 PCM，您需要使用一个可以处理音频文件 I/O 的库。其中一个库是 libsndfile，它可以读取和写入多种音频文件格式。

以下是使用 libsndfile 将 PCM 文件转换为 WAV 文件的简单示例：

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

该程序读取 PCM 音频文件，并将音频数据复制到新的 WAV 文件中。
对于反向操作，WAV 转 PCM，您只需交换输入和输出格式即可：

C：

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

请注意，您需要安装 libsndfile 库并将其链接才能编译此程序。您可以在 gcc 命令行中包含 `-lsndfile` 来实现这一点。
这段代码是一个简单示例，不包含错误检查。在实际应用中，您应始终检查函数的返回值并适当处理错误。

## 3.14.1.8 获取 WAV 文件属性

要获取 PCM 和 WAV 等音频文件的参数，您可以在 C 中使用 libsndfile 库。该库提供读取音频文件属性的函数。

以下是使用 libsndfile 读取 WAV 文件属性的简单示例：

C：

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

该程序打开一个 WAV 文件并打印其采样率、声道数和格式。格式是一个位掩码，它同时编码了文件格式和采样格式。您可以使用 SF_FORMAT_TYPEMASK、SF_FORMAT_SUBMASK 和 SF_FORMAT_ENDMASK 掩码来提取格式的各个组件。

对于 PCM 文件，您需要提前知道采样率、声道数和采样格式，因为 PCM 格式不包含带有此信息的头文件。如果您知道这些参数，可以在打开文件之前在 SF_INFO 结构体中设置它们。

请注意，您需要安装 libsndfile 库并将其链接才能编译此程序。您可以在 gcc 命令行中包含 `-lsndfile` 来实现这一点。

这段代码是一个简单示例，不包含错误检查。在实际应用中，您应始终检查函数的返回值并适当处理错误。

