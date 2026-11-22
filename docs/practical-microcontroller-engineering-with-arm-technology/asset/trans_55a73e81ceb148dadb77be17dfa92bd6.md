

## 表 7.18. 用于配置和处理样本序列器的 API 函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| `void ADCSequenceConfigure( uint32_t ui32Base, uint32_t ui32SequenceNum, uint32_t ui32Trigger, uint32_t ui32Priority )` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。`ui32Trigger` 是启动样本序列的触发源。`ADC_TRIGGER_ALWAYS`... | 配置样本序列器的启动条件。已设置触发条件和优先级。`ADC_TRIGGER_` 值包括：`ADC_TRIGGER_PROCESSOR`：由处理器生成的触发。`ADC_TRIGGER_EXTERNAL_T0TRIGGER`：由外部 GPIO 引脚生成的触发。`ADC_TRIGGER_TIMER`：由定时器生成的触发。`ADC_TRIGGER_PWM0`：由第 n 个 PWM 生成器生成的触发。`ADC_TRIGGER_ALWAYS`：触发始终被置位。 |
| `void ADCSequenceStepConfigure( uint32_t ui32Base, uint32_t ui32SequenceNum, uint32_t ui32Step, uint32_t ui32Config )` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。`ui32Step` 是要配置的步骤。`ui32Config` 是此步骤的配置。`ADC_CTL_CH0`... | 为序列中的一个样本配置 ADC。可以通过 `ui32Config` 对样本进行配置：`ADC_CTL_IE`：当此样本转换时，中断被置位。`ADC_CTL_END`：此序列的最后一个样本（序列可以少于八个条目）。`ADC_CTL_D`：设置时选择差分模式。`ADC_CTL_TS`：可以选择内部温度传感器（`ADC_CTL_TS` 位）。`ADC_CTL_BP`：选择缓冲模拟输入作为此样本的源（`ADC_CTL_END` 位）。可以配置为在步骤完成时引起中断（`ADC_CTL_IE` 位）。 |
| `void ADCSequenceEnable( uint32_t ui32Base, uint32_t ui32SequenceNum )` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。 | 启用指定的样本序列器，以便在触发时被捕获。样本序列器必须在启用前配置。 |
| `void ADCSequenceDisable( uint32_t ui32Base, uint32_t ui32SequenceNum )` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。 | 禁用样本序列器。样本序列器应在配置前禁用。 |
| `int32_t ADCSequenceDataGet( uint32_t ui32Base, uint32_t ui32SequenceNum, uint32_t *pui32Buffer )` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。`pui32Buffer` 是数据存储的地址。 | 获取样本序列器的捕获数据。此函数将数据从指定样本序列器输出 FIFO 复制到内存驻留缓冲区。硬件 FIFO 中可用的样本数量被复制到缓冲区，该缓冲区被假定足够大以容纳那么多样本。 |

## 表 7.19. 用于配置和控制处理器触发的 API 函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| `void ADCProcessorTrigger( uint32_t ui32Base, uint32_t ui32SequenceNum )` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。`ADC_TRIGGER_WAIT` 或 `ADC_TRIGGER_SIGNAL` 可选地按位或到其中。 | 如果样本序列触发是 `ADC_TRIGGER_PROCESSOR`，则触发由处理器发起的样本序列。如果 `ADC_TRIGGER_WAIT` 按位或到序列号中，处理器不会返回，直到触发到指定 `ADC_TRIGGER_SIGNAL` 的不同 ADC 模块，从而允许多个 ADC 从处理器发起的触发以同步方式启动。 |

`ADC_TRIGGER_PROCESSOR`。这意味着样本序列器由默认源（处理器）触发。

如果使用多个触发源来触发不同的样本序列器，则应使用参数 `ADC_TRIGGER_WAIT` 并将其与选定的样本序列器号（SSn）按位或，以等待实际触发源 `ADC_TRIGGER_SIGNAL` 到来。

此函数不返回任何内容。

## 7.5.7.3 配置和处理 ADC 中断 API 函数

如我们在 7.5.3.3.2 节中讨论的，要配置和处理 ADC 相关中断，应使用以下四个寄存器：

- ADC 样本序列器控制 (ADCSSCTLn) 寄存器
- ADC 原始中断状态 (ADCRIS) 寄存器
- ADC 中断屏蔽 (ADCIM) 寄存器
- ADC 中断状态和清除 (ADCISC) 寄存器

通过在 ADCSSCTLn 寄存器中设置 IEN 位，当选定样本转换为数字值时，可以产生中断。此中断在 ADCRIS 寄存器的相关 INRn 位中反映，通过将该位设置为 1 来设置 ADC 原始中断。如果 ADCIM 寄存器中的 MASKn 位设置为 1 以启用此原始中断，则此原始中断可以发送到 NVIC 以进行进一步处理。通过在 ADCISC 寄存器中设置相关 INn 位，ADCISC 寄存器中的 INn 位和 ADCRIS 寄存器中的 INRn 位都可以清除为 0。

在 TivaWare™ Peripheral Driver Library 中，六个 API 函数用于将这四个寄存器匹配起来以处理任何 ADC 相关中断。表 7.20 显示了这些 API 函数。

对于 ADCIntRegister() 函数，第三个参数 pfIntHandler 是中断处理程序或中断服务子程序 (ISR) 的指针或入口地址，用于响应和处理相关 ADC 中断。

对于 ADCIntStatus() 函数，第三个参数 bMasked 是一个布尔输入变量。如果此值为 False，则返回 ADCRIS 寄存器中 INRn 位的状态或值。此位值仅表示已发生 ADC 原始中断，但如果 ADCIM 寄存器中的 MASKn 位未设置为 1 以启用此发送操作，则可能不会发送到 NVIC 进行处理。但是，如果 bMasked 的值为 True，则返回 ADCISC 寄存器中 INn 位的值，以指示此 ADC 原始中断是否已发送到 NVIC 进行进一步处理，或此中断是否已被 ADCIM 寄存器禁用或屏蔽。

使用这些函数处理任何 ADC 相关中断时，必须遵循以下操作顺序：

- 必须先调用或执行 ADCIntRegister() 以设置中断处理程序来处理可能发生的任何 ADC 相关中断。
- 其次必须调用或执行 ADCIntEnable() 以启用中断。
- 必须执行 ADCIntClear() 以清除当前中断，以便启用可能发生的下一个中断。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| `void ADCIntRegister( uint32_t ui32Base, void (*pfnHandler)(void), uint32_t ui32SequenceNum)` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。`pfnHandler` 是在 ADC 样本序列器中断发生时要调用的函数的指针。 | 为 ADC 中断注册中断处理程序。设置在发生样本序列器中断时要调用的处理程序。此函数在中断控制器中启用全局中断；必须使用 ADCIntEnable() 启用序列器中断。中断处理程序有责任通过 ADCIntClear() 清除中断源。 |
| `void ADCIntUnregister( uint32_t ui32Base, uint32_t ui32SequenceNum)` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。 | 注销 ADC 中断的中断处理程序。注销中断处理程序。此函数在中断控制器中禁用全局中断；必须通过 ADCIntDisable() 禁用样本序列器中断。 |
| `void ADCIntEnable( uint32_t ui32Base, uint32_t ui32SequenceNum)` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。 | 启用请求的样本序列器中断。在启用样本序列中断之前，会先清除任何未决中断。 |
| `void ADCIntDisable( uint32_t ui32Base, uint32_t ui32SequenceNum)` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。 | 禁用请求的样本序列器中断。 |
| `uint32_t ADCIntStatus( uint32_t ui32Base, uint32_t ui32SequenceNum, bool bMasked)` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。`bMasked` 为 false 表示需要原始中断状态，为 true 表示需要屏蔽中断状态。 | 获取当前中断状态。此函数返回指定样本序列器的中断状态。可以返回原始中断状态，或允许反映到处理器的中断状态。 |
| `void ADCIntClear( uint32_t ui32Base, uint32_t ui32SequenceNum)` | `ui32Base` 是 ADC 模块的基地址。`ui32SequenceNum` 是样本序列号。 | 清除样本序列器中断源。指定的样本序列器中断被清除，因此不再断言。此函数必须在中断处理程序中调用，以防止将来再次触发下一个中断。 |

还有其他可用于 ADC 模块的 API 函数。这里我们只讨论了最常用的函数。有关这些函数的更多详细信息，请参阅 TM4C123GH6PM 微控制器数据手册。

接下来，让我们构建一个示例项目，使用这些 API 函数来访问和控制 ADC0 样本序列器 0，以从通道 1 收集数据来测试这些 API 函数的功能。

## 7.5.7.4 使用 API 函数构建示例 ADC 项目

由于此项目非常简单且易于实现，我们只需创建一个 C 文件来包含所有代码。为了使用这些 API 函数，需要执行以下操作来设置构建和运行此项目的环境：

- 必须将 TivaWare™ Peripheral Driver Library 文件 driverlib.lib 添加到项目中。该文件位于 C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk。

