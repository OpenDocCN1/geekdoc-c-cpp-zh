

return 1;
}

// Get the actual sample rate
samplerate = audio_source_get_samplerate(source);

// Create Aubio pitch, tempo, and mfcc objects
aubio_pitch_t* pitch = new_aubio_pitch("default", WINDOW_SIZE, HOP_SIZE, samplerate);
aubio_tempo_t* tempo = new_aubio_tempo("default", WINDOW_SIZE, HOP_SIZE, samplerate);
aubio_mfcc_t* mfcc = new_aubio_mfcc(WINDOW_SIZE, N_FILTERS, MFCC_SIZE,
samplerate);

// Allocate buffers for the audio data and features
fvec_t* buffer = new_fvec(HOP_SIZE);
fvec_t* pitch_values = new_fvec(1);
fvec_t* tempo_values = new_fvec(1);
fvec_t* mfcc_values = new_fvec(MFCC_SIZE);

// Read the audio data and extract the features
uint_t read_samples = 0;
do {
aubio_source_do(source, buffer, &read_samples);
aubio_pitch_do(pitch, buffer, pitch_values);
aubio_tempo_do(tempo, buffer, tempo_values);
cvec_t* complex_buffer = new_cvec(WINDOW_SIZE);
aubio_pvoc_t* pv = new_aubio_pvoc(WINDOW_SIZE, HOP_SIZE);
aubio_pvoc_do(pv, buffer, complex_buffer);
aubio_mfcc_do(mfcc, complex_buffer, mfcc_values);
del_aubio_pvoc(pv);
del_cvec(complex_buffer);
} // Print the feature values
printf("Pitch: %f, Tempo: %f, MFCC: [%f", pitch_values->data[0], tempo_values->data[0], mfcc_values->data[0]);
for (uint_t i = 0; i < MFCC_SIZE; i++) {
printf("%f", mfcc_values->data[i]);
if (i < MFCC_SIZE - 1) {
printf(", ");
}
}
printf("\\n");
} while (read_samples == HOP_SIZE);

// Clean up
del_aubio_source(source);
del_aubio_pitch(pitch);
del_aubio_tempo(tempo);
del_aubio_mfcc(mfcc);
del_fvec(buffer);
del_fvec(pitch_values);
del_fvec(tempo_values);
del_fvec(mfcc_values);

return 0;
}

在这个程序中，我们首先打开输入文件并创建一个 Aubio 源对象。随后，我们生成用于音高、节奏和 MFCC（梅尔频率倒头系数，是音色的一种度量）的 Aubio 对象。

然后，我们分配缓冲区来保存音频数据和特征值。音频数据从输入文件中读取，并使用 `aubio_pitch_do`、`aubio_tempo_do` 和 `aubio_mfcc_do` 函数提取特征。

最后，打印提取的特征值。此过程将持续进行，直到输入文件中的所有音频数据都被处理完毕。

本程序演示了如何在 C 语言中使用 Aubio 库从音频文件中提取基本音频特征。所得的特征值可用于各种音频分析任务，例如流派分类、音乐推荐和节拍检测。

- 音高（Pitch）是声音的感知频率。它以赫兹（Hz）为单位进行测量。音高的值取决于当前时间点音频中存在的主导频率。

- **节奏（Tempo）**是给定音乐作品的速度或节拍。它通常以每分钟拍数（BPM）表示。然而，在你的输出中，节奏值始终为 0.000000，这可能是因为在给定的音频窗口中未检测到任何节拍，或者是由于特定的节奏检测方法对你的音频输入未按预期工作。

- **MFCC**（梅尔频率倒头系数）是一种常用于语音和音乐信号处理的频谱表示形式。它是一组描述音频信号功率谱形状的值，提供了一种其谱特征的“指纹”。

## 3.14.4 使用 SDL 库播放音频

在本章中，我们将探讨如何在 C 编程语言中播放声音。我们将演示如何加载音频文件并使用名为 SDL（简单直接媒体层）的库来播放它，这段代码将允许我们以感官的方式验证对音频文件执行的所有操作。

### 步骤 1：设置 SDL 库

在 C 中播放声音之前，我们需要设置 SDL 库。SDL 为多媒体操作（包括声音播放）提供了一个简单且跨平台的解决方案。

你可以从官方网站下载 SDL 库：https://github.com/libsdl-org/SDL/releases 并按照特定于你操作系统的安装说明进行操作。

### 步骤 2：包含必要的头文件并初始化 SDL，加载并播放音频文件

```c
#include <stdio.h>
#include <SDL2/SDL.h>

int main() {
if (SDL_Init(SDL_INIT_AUDIO) < 0) {
printf("SDL initialization failed: %s\n", SDL_GetError());
return 1;
}

SDL_AudioSpec wavSpec;
Uint8* wavBuffer;
Uint32 wavLength;

if (SDL_LoadWAV("sound.wav", &wavSpec, &wavBuffer, &wavLength) == NULL) {
printf("Failed to load sound.wav: %s\n", SDL_GetError());
SDL_FreeWAV(wavBuffer);
SDL_Quit();
return 1;
}

SDL_AudioDeviceID deviceId = SDL_OpenAudioDevice(NULL, 0, &wavSpec, NULL, 0);
if (deviceId == 0) {
printf("Failed to open audio device: %s\n", SDL_GetError());
SDL_FreeWAV(wavBuffer);
SDL_Quit();
return 1;
}

SDL_QueueAudio(deviceId, wavBuffer, wavLength);
SDL_PauseAudioDevice(deviceId, 0);
SDL_Delay(5000); // Play sound for 5 seconds

SDL_CloseAudioDevice(deviceId);
SDL_FreeWAV(wavBuffer);
SDL_Quit();
return 0;
}
```

在上述代码中，我们首先定义必要的变量：`wavSpec` 用于保存音频规格，`wavBuffer` 用于存储音频数据，`wavLength` 用于存储音频数据的长度。
接下来，我们使用 `SDL_LoadWAV` 将声音文件 `sound.wav` 加载到 `wavSpec`、`wavBuffer` 和 `wavLength` 变量中。如果加载失败，我们将打印错误消息，使用 `SDL_FreeWAV` 释放内存，使用 `SDL_Quit` 退出 SDL，并从程序返回。

然后，我们使用 `SDL_OpenAudioDevice` 打开音频设备并获取 `deviceId`。如果设备打开失败，我们将打印错误消息，释放内存，退出 SDL，并从程序返回。
接下来，我们使用 `SDL_QueueAudio` 排队音频数据，使用 `SDL_PauseAudioDevice` 取消暂停音频设备，并使用 `SDL_Delay` 引入 5 秒的延迟以允许声音播放。
最后，我们使用 `SDL_CloseAudioDevice` 关闭音频设备，释放内存，退出 SDL，并从程序返回。

### 步骤 3：编译并运行程序

要编译程序，你需要链接 SDL 库。使用以下命令：

```bash
gcc -o sound_program sound_program.c -lSDL2
```

将 `sound_program` 替换为你想要的可执行文件名，并将 `sound_program.c` 替换为你的源文件名。

运行编译后的程序，它应该加载并播放声音文件 `sound.wav`。

### 结论

在本章中，我们探讨了如何使用 SDL 库在 C 语言中播放声音。我们介绍了初始化 SDL、加载音频文件以及通过音频设备播放的步骤。有了这些知识，你可以扩展代码以处理不同的音频格式、实现控件，并将声音功能集成到你的 C 程序中。

## 3.15 使用 OpenCL 进行并行计算

OpenCL（Open Computing Language 的缩写）是一个彻底改变并行计算世界的框架。它是一种开放标准，用于编写在异构平台上运行的代码，包括 CPU、GPU、DSP 和其他类型的处理器。本章深入探讨 OpenCL 的迷人世界，探索其历史、目标、方法论和未来方向。

### OpenCL 的简史

OpenCL 由 Apple Inc. 构思，随后由 Khronos Group 开发和维护，Khronos Group 是一个致力于创建开放标准 API 的非营利联盟。最初的构想由 Apple 于 2008 年 6 月提出，第一个版本 OpenCL 1.0 于 2009 年 12 月由 Khronos Group 批准。

OpenCL 的发展是由对统一、跨平台解决方案日益增长的需求所驱动的，以利用多核处理器和图形处理单元（GPU）的能力进行通用计算。自诞生以来，OpenCL 已经经历了多次修订，每个版本都引入了新功能和改进，以提高性能和可用性。截至我的知识截止时间 2021 年 9 月，最新版本是 OpenCL 3.0，发布于 2020 年 9 月。

### OpenCL 的目标

OpenCL 的主要目标是提供一个使用基于任务和数据的并行性进行并行计算的标准接口。它旨在利用异构平台的计算能力，允许开发者编写高效、可移植的代码，这些代码可以在广泛的硬件架构上运行。

