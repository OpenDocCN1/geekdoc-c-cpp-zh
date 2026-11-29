

## 清单 9-3 Audio_StreamOpen()

```c
CPU_CRITICAL_ENTER();

if (AudioStream_State != AUDIO_STREAM_CLOSED) {
    CPU_CRITICAL_EXIT();
    return (DEF_FAIL);
}

AudioStream_State        = AUDIO_STREAM_OPENED;          // (9)
AudioStream_BytesPerSample = bits_per_sample;
AudioStream_SampleFreq   = sample_freq;
AudioStream_Channels     = ch;
AudioStream_Fmt          = fmt;
AudioStream_PWMPer       = pwm_per;
AudioStream_Buffering    = DEF_TRUE;

AudioBuf_Qth             = q_th;
CPU_CRITICAL_EXIT();

*p_samples_buf = AUDIO_CFG_BUF_SIZE /
                 (AUDIO_PWM_BITS_PER_SAMPLE + DEF_OCTET_NBR_BITS - 1u) /
                 DEF_OCTET_NBR_BITS;

if ((ch == 2u) ||
    (fmt == AUDIO_STREAM_FMT_04_ADPCM)) {    // (10)
    AudioBuf_Aux = AudioBuf_Get();
} else {
    AudioBuf_Aux = (AUDIO_BUF *)0;
}

if (fmt == AUDIO_STREAM_FMT_04_ADPCM) {    // (11)
    R_adpcm_initDec(&AudioADPCM_Env);
}

PWM_Cfg(pwm_per, skip_cnt);                  // (12)

return (DEF_OK);
}
```

- 19-3(1) 音频管理器支持四种不同的采样格式：
  - AUDIO_STREAM_FMT_04_ADPCM: ADPCM 编码的采样
  - AUDIO_STREAM_FMT_08_UNSIGNED: 无符号 8 位采样 (0...255)
  - AUDIO_STREAM_FMT_16_UNSIGNED: 无符号 16 位采样 (0...65535)
  - AUDIO_STREAM_FMT_16_SIGNED: 有符号 16 位采样 (-32768...32767)

- 19-3(2) 未压缩 PCM 音频流的声道数限制为单声道和立体声。仅支持单声道 ADPCM 音频流。

- 19-3(3) 音频管理器仅支持以下采样率：8000、11025、16000、22050、24000、32000、44100 和 48000 Hz。

- 19-3(4) BSP_CPU_PerClkFreq() 用于获取外设时钟频率。它必须允许 MTU 计数器的两倍过采样。

- 19-3(5) MTU9 具有中断跳过功能，用于创建音频流的过采样。例如，在 48 MHz 外设时钟下，44100 Hz 采样率的音频流每个采样点将跳过 48000000 / (44100 x 256 x 2) = 2 个中断。

- 19-3(6) PWM 周期基于外设时钟频率、音频流采样率和中断跳过次数计算得出。例如，在 48 MHz 外设时钟下，44100 Hz 采样率的音频流将需要 48000000 / (44100 x 2) = 544 个计数的 PWM 周期。

- 19-3(7) DTC 传输激活的音频缓冲区队列阈值基于音频流格式和配置的缓冲阈值 AUDIO_CFG_BUF_TH 计算得出。

- 19-3(8) 立体声和 ADPCM 音频流需要一个辅助缓冲区用于内部处理。

- 19-3(9) 音频流的状态设置为“打开”状态。

- 19-3(10) 为立体声或 ADPCM 音频流分配辅助缓冲区。

- 19-3(11) 对于 ADPCM 音频流，初始化 ADPCM 解码器。

- 19-3(12) 通过使用指定周期和中断跳过次数配置 MTU8 和 MTU9 来初始化 PWM 输出。

清单 9-4 显示了音频缓冲区入队函数以及将音频流样本从 8 位未压缩 PCM 输入转换为 PWM 输出样本所需的处理。

## 清单 9-4 AudioBuf_Enqueue()

```c
void AudioBuf_Enqueue (AUDIO_BUF *p_buf)
{
    AUDIO_BUF    *p_last;
    CPU_INT08U   *p_buf_data_08;
    CPU_INT16U   *p_buf_data_16;
    CPU_INT16U   *p_buf_aux_16;
    CPU_INT16U   *p_sample_aux_16;
    CPU_SIZE_T   buf_ix;
    CPU_SIZE_T   buf_alt_ix;
    CPU_SIZE_T   buf_cnt;
    CPU_INT16S   sample_16;
    CPU_SIZE_T   nbr_samples;
    CPU_INT16U   vol;
    CPU_INT16U   dec;
    CPU_SR_ALLOC();

    if (p_buf == (AUDIO_BUF *)0) {
        return;
    }

    if (AudioStream_State != AUDIO_STREAM_OPENED) {
        AudioOut_Abort(p_buf);
        return;
    }

    if (p_buf->Samples == 0u) {
        AudioOut_Abort(p_buf);
        return;
    }

    switch (AudioStream_Fmt) {
        case AUDIO_STREAM_FMT_04_ADPCM:
            break;

        case AUDIO_STREAM_FMT_08_UNSIGNED:
            p_buf_data_08 = (CPU_INT08U *)p_buf->DataPtr;
            p_buf_data_16 = (CPU_INT16U *)p_buf->DataPtr;

            vol = (CPU_INT32U)(AudioStream_PWMPer * AudioStream_Vol) / DEF_INT_08U_MAX_VAL;

            switch (AudioStream_Channels) {
                case 1u:
                    nbr_samples = p_buf->Samples;                                (4)
                    buf_ix = nbr_samples - 1u;
                    for (buf_cnt = 0u; buf_cnt < nbr_samples; buf_cnt++) {
                        sample_16 = p_buf_data_08[buf_ix];
                        sample_16 -= 128;                                        (5)
                        sample_16 *= vol;
                        sample_16 /= 100;
                        sample_16 <<= AudioStream_FWPerm / 2;                    (6)
                        p_buf_data_16[buf_ix] = sample_16;                       (7)
                        buf_ix--;
                    }
                    break;

                case 2u:
                    p_buf_aux_16 = (CPU_INT16U *)AudioBuf_Aux->DataPtr;
                    nbr_samples = p_buf->Samples / 2u;
                    for (buf_ix = 0u, buf_aux_ix = 0u; buf_ix < nbr_samples; buf_ix++, buf_aux_ix += 2u) {
                        sample_16 = p_buf_data_08[buf_aux_ix + 1u];              (8)
                        sample_16 -= 128;
                        sample_16 *= vol;
                        sample_16 /= 100;
                        sample_16 <<= AudioStream_FWPerm / 2;
                        p_buf_aux_16[buf_ix] = sample_16;

                        sample_16 = p_buf_data_08[buf_aux_ix];                   (9)
                        sample_16 -= 128;
                        sample_16 *= vol;
                        sample_16 /= 100;
                        sample_16 <<= AudioStream_FWPerm / 2;
                        p_buf_data_16[buf_ix] = sample_16;                       (10)
                    }

                    Mem_Copy((CPU_INT08U *)p_buf->DataPtr + (AUDIO_CFG_BUF_SIZE / 2u),
                             p_buf_aux_16,
                             nbr_samples * sizeof(CPU_INT16U));
                    break;

                default:
                    AudioBuf_Abort(p_buf);
                    return;
            }
            break;

        case AUDIO_STREAM_FMT_16_UNSIGNED:
            ...
            break;
        case AUDIO_STREAM_FMT_16_SIGNED:
            ...
            break;
        default:
            AudioBuf_Abort(p_buf);
            return;
    }

    CPU_CRITICAL_ENTER();

    if (AudioBuf_Q_Entries == 0u) {
        AudioBuf_Q_HeadPtr = p_buf;
    } else {
        p_last = AudioBuf_Q_TailPtr;
        p_last->NextPtr = p_buf;
    }

    AudioBuf_Q_TailPtr = p_buf;
    AudioBuf_Q_Entries++;

    if ((AudioStream_Buffering == DEF_TRUE) &&
        (AudioBuf_Q_Entries > AudioBuf_QTh)) {
        AudioStream_Buffering = DEF_FALSE;
        p_buf = AudioBuf_Q_HeadPtr;
        CPU_CRITICAL_EXIT();
        DTC_SetXfer(p_buf);
    } else {
        DTC_En();
    }
    CPU_CRITICAL_EXIT();
}
```

- 19-4(1) 音频缓冲区入队函数检查音频流状态是否为“打开”，以避免在调用 AudioStream_Close() 后继续音频播放。音频缓冲区通过 AudioBuf_Abort() 返回到空闲音频缓冲区池。

- 19-4(2) 如果没有向音频缓冲区写入任何样本，则该缓冲区仅通过 `AudioBuf_Abort()` 返回到空闲音频缓冲区池。

- 19-4(3) 音频管理器支持为每个待入队的音频缓冲区更改音量。音频流音量通过 `AudioStream_VolSet()` 进行调整。由于 PWM 范围取决于采样率，输入样本也必须缩放到完整的 PWM 范围。这两项操作合并为单个音量因子。

- 19-4(4) 对于单声道音频流，输入样本的缩放就地进行。由于 PWM 样本需要 16 位分辨率，仅将音频缓冲区的一半提供给应用程序，以便扩展使用缓冲区的剩余空间。

- 19-4(5) 在缩放输入样本之前，每个样本必须转换为有符号值。这允许对正负样本值进行正确的缩放。

- 19-4(6) 由于 PWM 样本是无符号值，缩放后的输入样本必须移位到 PWM 范围的一半。

- 19-4(7) 将输入样本转换为 PWM 样本后，该值存储在音频缓冲区中。音频缓冲区按逆序处理，以避免任何输入样本被从 8 位到 16 位的扩展所覆盖。

- 19-4(8) 对于立体声音频流，输入样本的处理需要一个辅助缓冲区来去交织左声道和右声道样本。右声道样本被处理并存储在辅助缓冲区中。

- 19-4(9) 左声道样本被处理并存储在音频缓冲区的前半部分。

- 19-4(10) 缩放和去交织过程完成后，辅助缓冲区的样本被复制到音频缓冲区的后半部分。

- 19-4(11) 如果音频缓冲区队列中没有任何元素，则包含转换后输入样本的音频缓冲区将作为第一个元素入队。

- 19-4(12) 如果音频缓冲区队列不为空，后续音频缓冲区将作为最后一个元素入队。

