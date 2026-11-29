

```c
#endif

/* Display sensor data and erase previous data */
printf("\0033\0144");
printf("X-NUCLEO-IKS01A2 sensor dashboard\n\n");
/* lsm6dsl accel */
printf("LSM6DSL: Accel (m.s-2):"
       " x: %.1f, y: %.1f, z: %.1f\n",
       sensor_value_to_double(&accel[0]),
       sensor_value_to_double(&accel[1]),
       sensor_value_to_double(&accel[2]));
/* lsm6dsl gyro */
printf("LSM6DSL: Gyro (dps):"
       " x: %.3f, y: %.3f, z: %.3f\n",
       sensor_value_to_double(&gyro[0]),
       sensor_value_to_double(&gyro[1]),
       sensor_value_to_double(&gyro[2]));
#ifdef CONFIG_LSM6DSL_EXT0_LPS22HB
printf("LSM6DSL: Temperature: %.1f C\n",
       sensor_value_to_double(&temp));
printf("LSM6DSL: Pressure:%.3f kPa\n",
       sensor_value_to_double(&press));
#endif
#ifdef CONFIG_LSM6DSL_EXT0_LIS2MDL
printf("LSM6DSL: Magn (gauss):"
       " x: %.3f, y: %.3f, z: %.3f\n",
       sensor_value_to_double(&magn[0]),
       sensor_value_to_double(&magn[1]),
       sensor_value_to_double(&magn[2]));
#endif
#ifdef CONFIG_LSM6DSL_TRIGGER
    printk("%d: lsm6dsl acc trig %d\n",
           cnt++, lsm6dsl_trig_cnt);
#endif
    k_sleep(K_MSEC(2000));
}
}
}
```

## 摘要

本章介绍了 Zephyr RTOS 设备驱动程序模型以及 devicetrees 在其中发挥的关键作用。回顾了 devicetree 语法，以及使用绑定文件（采用 YAML 语法编写）来描述 devicetree 内容（包括数据类型）应遵循的规则。回顾了基于 devicetree 的设备头文件的生成过程及其在实际应用中的使用方式。回顾了 I2C 和 SPI 协议的基础知识，最后，探讨了一个涉及使用实际 I2C 传感器设备的应用程序示例。

## 参考文献

- 1. 由 Em3rgent0rdr 提供 - 原创作品，CC0 https://commons.wikimedia.org/w/index.php?curid=134759387
- 2. www.electronicshub.org/how-to-use-i2c-in-stm32f103c8t6/
- 3. https://github.com/devicetree-org/devicetree-specification/releases/download/v0.4-rc1/devicetree-specification-v0.4-rc1.pdf
- 4. Zephyr 项目 devicetree 文档 https://docs.zephyrproject.org/2.7.5/guides/dts/intro.html
- 5. Zephyr 开发者峰会 (2021) 演示文稿。“深入探讨 Zephyr 2.5（及 2.6）设备模型 www.youtube.com/watch?v=sWaxQyIGeBY
- 6. Zephyr\samples\shields\x_nucleo_iks01a2\sensorhub\
- 7. www.st.com/resource/en/datasheet/lsm6dsl.pdf
- 8. https://docs.zephyrproject.org/latest/build/dts/api/bindings/i2c.nordic,nrf-twim.html
- 9. https://developer.nordicsemi.com/nRF_Connect_SDK/doc/latest/nrfx/drivers/twim/index.html

## 使用 Renode 构建 Zephyr RTOS 应用程序

开发相对复杂的嵌入式系统应用程序时，在实际硬件可用之前开始开发固件和应用程序软件非常有用。基于所选目标处理器的开发套件很有用，但有限，因为它们可能不支持实际应用中将使用的所有外设。许多开发套件支持添加（插入）外设，要么是因为它们提供 Arduino 连接器，可以使用包含所需外设的扩展板，要么是因为它们提供 PMod [1] 连接器或 Mikroe [2] 连接器等连接器，用于连接各种传感器和外设。另一种方法是使用 Renode 等仿真器来仿真目标系统，并在其上开发和测试应用程序代码。

Zephyr RTOS 在物联网嵌入式应用开发中的使用正在迅速增长，换句话说，即涉及多个设备的应用，这些设备是可能包含有线和无线通信链路的网络的一部分，这受到 Nordic、STM、Microchip 和 Silabs 等公司采用 Zephyr RTOS 的推动。

越来越多的复杂应用正在按照越来越紧的开发期限进行开发。一些应用除了必须满足实时要求外，还涉及安全关键和安全应用。因此，需要在硬件开发的同时并行开发和测试应用程序代码及相关固件。

现代持续集成和持续交付方法依赖于能够自动化测试、版本控制和交付。测试和测试自动化可以从使用 Renode 等功能强大且可扩展的仿真器中受益。

除了用于开发和测试联网多节点应用程序外，Renode 还可用于单节点应用程序的开发，尤其是在实际目标开发板尚不可用的情况下。

仿真器与模拟器并非同一回事。区分两者的一个好方法是想象汽车模拟器或飞行模拟器。如果汽车或飞行模拟器实际上可以将用户从一个地方带到另一个地方，那么它就是一个仿真器。

复杂的应用程序开发可能涉及部分模拟和部分仿真，例如，仿真微控制器内核，但模拟外设、传感器或通信链路。

为了将 Renode 放在适当的上下文中，区分模拟器和仿真器，并考虑在嵌入式系统应用开发中使用仿真器和模拟器的优缺点非常重要。

| | 仿真器 | 模拟器 |
|---|---|---|
| 目的 | 替代实际设备 | 揭示应用程序行为 |
| 编程 | 汇编和编译的高级语言代码 | 使用模拟器 API 的高级语言 |
| 被模仿的环境 | 软件和硬件两方面 | 软件的最终行为（用户将体验到的内容） |
| 性能 | 可能较慢 | 通常运行编译后的代码，因此更快 |
| 用例 | 详细内部行为级别的测试 | 外部（可见/体验）行为的测试 |

## 模拟器用例

- 在目标设备未确定、不可用或价格昂贵时开发软件
- 在评估应用程序如何与用户或某些外部环境交互时
- 检查使用不同类型外设的影响，例如：
  - 使用屏幕尺寸和屏幕分辨率不同的 UI（用户界面）设备

## 仿真器用例

- 检查应用程序软件如何与硬件或硬件与操作系统 (OS) 的组合进行交互
- 注意：可能无法仿真所有硬件单元。
- 在持续集成测试方法中，例如，在使用敏捷开发方法论且要求在项目生命周期早期阶段进行测试时
- 基于仿真器的自动化测试可以在开发生命周期期间并行进行测试
- 更强大/更有洞察力的调试，涉及测量诸如以下内容：
  - CPU 负载
  - 内存消耗
  - 网络负载

## 模拟器和仿真器的优势

- 在测试网络应用程序性能时节省成本，因为无需实际构建和管理物理网络
- 能够利用云计算的可扩展性和按需付费优势，根据需要进行扩展
  - 以及相对容易的云部署
- 使用虚拟仿真器和模拟器设备进行测试自动化的便利性

## 模拟器和仿真器的劣势

- 由于模拟器和仿真器是虚拟副本而非实际设备，测试结果可能不完全准确。有必要意识到可能出现假阳性和假阴性结果。
- 并非所有功能都可以使用仿真器和模拟器进行测试，例如：
  - 电池性能
  - CPU 性能
  - 内存消耗
  - 视频和音频质量
  - 涉及 Wi-Fi 和 BLE 网络等的连接问题
  - 颜色显示细节
- 跟上底层物理设备及其外设和驱动程序的更新。

## Renode

- Renode [3] 设计为一种“全系统仿真器”，可用于多设备上的持续集成和持续开发（CI/CD）场景。
- 它能够模拟具有多核和多种异构 CPU 的系统。

